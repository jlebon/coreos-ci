node {
    // XXX: we should drain what we need of pipeutils into coreos-ci-lib
    shwrap("rm -rf pipe && git clone https://github.com/coreos/fedora-coreos-pipeline --depth=1 pipe")
    // these are script global vars
    pipeutils = load("pipe/utils.groovy")
    // XXX: should use load_pipecfg but it checks for arch availability
    pipecfg = readYaml(file: "pipe/config.yaml")
}

properties([
    parameters([
        string(name: 'OVERRIDES',
               defaultValue: "",
               description: 'Space-separated list of Bodhi or Koji URLs'),
        choice(name: 'STREAM',
               choices: pipeutils.streams_of_type(pipecfg, 'development') +
                        pipeutils.streams_of_type(pipecfg, 'mechanical'),
               description: 'CoreOS development stream to test'),
        string(name: 'SKIP_TESTS_ARCHES',
               description: 'Space-separated list of architectures to skip tests on',
               defaultValue: "",
               trim: true),
        string(name: 'COREOS_ASSEMBLER_IMAGE',
               description: 'Override coreos-assembler image to use',
               defaultValue: "",
               trim: true),
        booleanParam(name: 'ALLOW_KOLA_UPGRADE_FAILURE',
                     defaultValue: false,
                     description: "Don't error out if upgrade tests fail (temporary)"),
    ]),
    buildDiscarder(logRotator(
        numToKeepStr: '100',
        artifactNumToKeepStr: '30'
    )),
    durabilityHint('PERFORMANCE_OPTIMIZED')
])

// we'll use the first override as our description
def descPrefix = ""

def bodhi_update_ids = []
def koji_build_ids = []
for (url in params.OVERRIDES.split()) {
    if (url.startsWith("https://bodhi.fedoraproject.org/updates/")) {
        bodhi_update_ids += url - "https://bodhi.fedoraproject.org/updates/"
        descPrefix = descPrefix ?: bodhi_update_ids[0]
    } else if (url.startsWith("https://koji.fedoraproject.org/koji/buildinfo?buildID=")) {
        koji_build_ids += url -  "https://koji.fedoraproject.org/koji/buildinfo?buildID="
        descPrefix = descPrefix ?: koji_build_ids[0]
    } else {
        error("don't know how to handle override URL $url")
    }
}

if (bodhi_update_ids.size() == 0 && koji_build_ids.size() == 0) {
    error("no overrides provided")
}

// runtime parameter always wins
def cosa_img = params.COREOS_ASSEMBLER_IMAGE
cosa_img = cosa_img ?: pipeutils.get_cosa_img(pipecfg, params.STREAM)
def stream_info = pipecfg.streams[params.STREAM]

// Keep in sync with build.Jenkinsfile
def cosa_memory_request_mb = 10.5 * 1024 as Integer
def ncpus = ((cosa_memory_request_mb - 512) / 1536) as Integer

currentBuild.description = "[${descPrefix}] Pending"

cosaPod(image: cosa_img,
        cpu: "${ncpus}", memory: "${cosa_memory_request_mb}Mi",
        serviceAccount: "jenkins") {
timeout(time: 150, unit: 'MINUTES') {
try {
    // resolve to a better title if it's Bodhi
    if (!bodhi_update_ids.isEmpty()) {
        descPrefix = shwrapCapture("curl -sSL https://bodhi.fedoraproject.org/updates/${bodhi_update_ids[0]} | jq -r .update.title")
    }
    currentBuild.description = "[${descPrefix}] Running"

    def branch = pipeutils.get_source_config_ref_for_stream(pipecfg, params.STREAM)
    def src_config_commit = shwrapCapture("""
        git ls-remote ${pipecfg.source_config.url} refs/heads/${branch} | cut -d \$'\t' -f 1
    """)
    shwrap("cosa init --branch ${branch} --commit=${src_config_commit} ${pipecfg.source_config.url}")

    // Initialize the sessions on the remote builders
    def arches = pipeutils.get_additional_arches(pipecfg, params.STREAM) as Set
    arches = arches.intersect(pipeutils.get_supported_additional_arches()).plus("x86_64").minus("aarch64")
    def archinfo = arches.collectEntries{[it, [session: ""]]}
    stage("Initialize Remotes") {
        parallel archinfo.keySet().collectEntries{arch -> [arch, {
            if (arch != "x86_64") {
                pipeutils.withPodmanRemoteArchBuilder(arch: arch) {
                    archinfo[arch]['session'] = shwrapCapture("""
                    cosa remote-session create --image ${cosa_img} --expiration 4h --workdir ${env.WORKSPACE}
                    """)
                    withEnv(["COREOS_ASSEMBLER_REMOTE_SESSION=${archinfo[arch]['session']}"]) {
                        shwrap("""
                        cosa init --branch ${branch} --commit=${src_config_commit} ${pipecfg.source_config.url}
                        """)
                    }
                }
            }
        }]}
    }

    // BuildFetch
    stage("BuildFetch") {
        def parallelruns = [:]
        for (architecture in archinfo.keySet()) {
            def arch = architecture
            parallelruns[arch] = {
                pipeutils.withOptionalExistingCosaRemoteSession(arch: arch, session: archinfo[arch]['session']) {
                    shwrap("""
                    cosa buildfetch --arch=${arch} \
                        --url https://builds.coreos.fedoraproject.org/prod/streams/testing-devel/builds \
                        --build 39.20231122.20.2
                    cosa buildfetch --arch=${arch} \
                        --url https://builds.coreos.fedoraproject.org/prod/streams/testing-devel/builds
                    """)
                }
            }
        }
        parallel parallelruns
        cosaChangelog()
    }

    // Download overrides
    stage("Download Overrides") {
        def parallelruns = [:]
        for (architecture in archinfo.keySet()) {
            def arch = architecture
            parallelruns[arch] = {
                pipeutils.withOptionalExistingCosaRemoteSession(arch: arch, session: archinfo[arch]['session']) {
                    for (id in bodhi_update_ids) {
                        // this would be `bodhi updates download`, but cosa doesn't have it and
                        // it doesn't seem worth pulling it in just for this
                        shwrap("""cosa shell -- env -C overrides/rpm sh -c '\
                                curl -sSL https://bodhi.fedoraproject.org/updates/${id} | \
                                jq -r .update.builds[].nvr | \
                                xargs -n 1 koji download-build --arch ${arch} --arch noarch'""")
                    }
                    for (id in koji_build_ids) {
                        // XXX: I think this will fail for a package that doesn't have noarch
                        // packages nor packages on $arch
                        shwrap("cosa shell -- env -C overrides/rpm koji download-build ${id} --arch ${arch} --arch noarch")
                    }
                }
            }
        }
        parallel parallelruns
    }

    def skip_tests_arches = params.SKIP_TESTS_ARCHES.split()
    def parallelruns = [:]
    for (architecture in archinfo.keySet()) {
        def arch = architecture
        if (arch in skip_tests_arches) {
            // The user has explicitly told us that it is OK to
            // skip tests on this architecture. Presumably because
            // they already passed in a previous run.
            continue
        }
        parallelruns[arch] = {
            pipeutils.withOptionalExistingCosaRemoteSession(arch: arch, session: archinfo[arch]['session']) {
                stage("${arch}:Fetch") {
                    shwrap("cosa fetch")
                }
                stage("${arch}:Build") {
                    shwrap("cosa build")
                }
                def n = ncpus - 1 // remove 1 for upgrade test
                kola2(cosaDir: env.WORKSPACE, parallel: n, arch: arch,
                     marker: arch, allowUpgradeFail: params.ALLOW_KOLA_UPGRADE_FAILURE)
                stage("${arch}:Build Metal") {
                    shwrap("cosa buildextend-metal")
                    shwrap("cosa buildextend-metal4k")
                }
                stage("${arch}:Build Live") {
                    shwrap("cosa buildextend-live --fast")
                    // Test metal4k with an uncompressed image and
                    // metal with a compressed one. Limit to 4G to be
                    // good neighbours and reduce chances of getting
                    // OOMkilled.
                    shwrap("cosa shell -- env XZ_DEFAULTS=--memlimit=4G cosa compress --artifact=metal")
                }
                stage("${arch}:kola:testiso") {
                    kolaTestIso2(cosaDir: env.WORKSPACE, arch: arch, marker: arch)
                }
                // Destroy the remote sessions. We don't need them anymore
                stage("${arch}:Destroy Remote") {
                    if (arch != "x86_64") {
                        shwrap("cosa remote-session destroy")
                    }
                }
            }
        }
    }
    parallel parallelruns

    currentBuild.description = "[${descPrefix}] ✔️"
    currentBuild.result = 'SUCCESS'
} catch (e) {
    currentBuild.description = "[${descPrefix}] ❌"
    currentBuild.result = 'FAILURE'
    throw e
}}} // cosaPod, timeout, and try finish here

def kola2(params = [:]) {
    def cosaDir = utils.getCosaDir(params)

    // this is shared between `kola run` and `kola run-upgrade`
    def platformArgs = params.get('platformArgs', "");
    def buildID = params.get('build', "latest");
    def arch = params.get('arch', "x86_64");
    def marker = params.get('marker', "");
    def rerun = ""
    if (!params.get('disableRerun', false)) {
        rerun = "--rerun"
        if (!params.get('disableRerunSuccess', false)) {
            // by default we'll allow rerun success for tests that need internet, but this can be overridden
            // by passing in a value to allowRerunSuccessArgs
            rerun += " --allow-rerun-success="
            rerun += params.get('rerunSuccessArgs', "tags=needs-internet")
        }
    }
    def archArg = "--arch=${arch}"

    // Define a unique token to be added to the file name uploads
    // Prevents multiple runs overwriting same filename in archiveArtifacts
    def token = shwrapCapture("uuidgen | cut -f1 -d-")

    // Create a unique output directory for this run of kola
    def outputDir = shwrapCapture("cd ${cosaDir} && cosa shell -- mktemp -d ${cosaDir}/tmp/kola-XXXXX")

    // list of identifiers for each run for log collection
    def ids = []

    // If given a marker then add it to the parallel run stage titles
    def titleMarker = marker == "" ? "" : "${marker}:"

    // A closure to help run kola. Common arguments and Error/Warning
    // handling are consolidated in this function as a convenience.
    def runKola = { id, action, args ->
        def rc = shwrapRc("""
            cd ${cosaDir}
            cosa kola ${action} ${rerun} --build=${buildID} --output-dir=${outputDir}/${id} \
                --on-warn-failure-exit-77 ${archArg} ${platformArgs} ${args}
        """)
        if (rc == 77) {
            warn("A warn:true test failed")
        } else if (rc != 0) {
            error("Script returned exit code ${rc}")
        }
    }

    // This is a bit obscure; what we're doing here is building a map of "name"
    // to "closure" which `parallel` will run in parallel. That way, we can
    // conditionally only add the `run_upgrades` stage if not explicitly
    // skipped.
    def kolaRuns = [:]
    kolaRuns["${titleMarker}kola"] = {
        def args = ""
        def id
        // Add the tests/kola directory, but only if it's not the same as the
        // src/config repo which is also automatically added.
        if (shwrapRc("""
            test -d ${env.WORKSPACE}/tests/kola
            configorigin=\$(cd ${cosaDir}/src/config && git config --get remote.origin.url)
            gitorigin=\$(cd ${env.WORKSPACE} && git config --get remote.origin.url)
            test "\$configorigin" != "\$gitorigin"
        """) == 0)
        {
            // The workspace name created by Jenkins is messy and dynamic, but
            // kola uses it to derive the test name. Let's fix it by using a
            // symlinked dir (x86_64) or copied dir (multi-arch).
            def name = shwrapCapture("basename \$(git config --get remote.origin.url) .git")
            if (arch == 'x86_64') {
                shwrap("mkdir -p /var/tmp/kola && ln -s ${env.WORKSPACE} /var/tmp/kola/${name}")
            } else {
                shwrap("""
                cd ${cosaDir} && cosa shell -- mkdir -p /var/tmp/kola
                cd ${cosaDir} && cosa remote-session sync ${env.WORKSPACE}/ :/var/tmp/kola/${name}/
                """)
            }
            args += "--exttest /var/tmp/kola/${name}"
        }
        def parallel = params.get('parallel', "auto");
        def extraArgs = params.get('extraArgs', "");
        def addExtTests = params.get('addExtTests', [])

        for (path in addExtTests) {
            args += " --exttest=${env.WORKSPACE}/${path}"
        }

        if (platformArgs != "" || extraArgs != "") {
            // There are two cases where we land here:
            //   1. The user passed `platformArgs`, which implies we're
            //      running cloud platform (non qemu) tests and don't need to
            //      worry about basic-qemu-scenarios or resource usage so we
            //      don't need to run reprovision tests separately.
            //   2. The user passed `extraArgs`. In that case they want more
            //      control over the kola run that might conflict with
            //      the --tag arguments we provide below. Let's just
            //      do a single run in that case.
            id = marker == "" ? "kola" : "kola-${marker}"
            ids += id
            runKola(id, 'run', "--parallel=${parallel} ${args} ${extraArgs}")
        } else {
            // basic run
            if (!params['skipBasicScenarios']) {
                id = marker == "" ? "kola-basic" : "kola-basic-${marker}"
                ids += id
                def skipSecureBootArg = ""
                if (params['skipSecureBoot']) {
                    skipSecureBootArg = "--skip-secure-boot"
                }
                runKola(id, 'run', "--basic-qemu-scenarios ${skipSecureBootArg}")
            }
            // normal run (without reprovision tests because those require a lot of memory)
            id = marker == "" ? "kola" : "kola-${marker}"
            ids += id
            runKola(id, 'run', "--tag='!reprovision' --parallel=${parallel} ${args}")

            // re-provision tests (not run with --parallel argument to kola)
            id = marker == "" ? "kola-reprovision" : "kola-reprovision-${marker}"
            ids += id
            runKola(id, 'run', "--tag='reprovision' ${args}")
        }
    }

    if (!params["skipUpgrade"]) {
        kolaRuns["${titleMarker}kola:upgrade"] = {
            // If upgrades are broken `cosa kola --upgrades` might
            // fail to even find the previous image so we wrap this
            // in a try/catch so allowUpgradeFail can work.
            def id = marker == "" ? "kola-upgrade" : "kola-upgrade-${marker}"
            ids += id
            try {
                runKola(id, 'run-upgrade',  "--upgrades")
            } catch(e) {
                // If we didn't even get logs then let's remove them from the list
                if (shwrapRc("cd ${cosaDir} && cosa shell -- test -d ${outputDir}/${id}") != 0) {
                    ids.remove(id)
                }
                if (params["allowUpgradeFail"]) {
                    warn(e.getMessage())
                } else {
                    throw e
                }
            }
        }
    }

    try {
        parallel(kolaRuns)
    } finally {
        for (id in ids) {
            // sanity check kola actually ran and dumped its output
            shwrap("cd ${cosaDir} && cosa shell -- test -d ${outputDir}/${id}")
            // collect the output
            shwrap("cd ${cosaDir} && cosa shell -- tar -C ${outputDir} -c --xz ${id} > ${env.WORKSPACE}/${id}-${token}.tar.xz || :")
            archiveArtifacts allowEmptyArchive: true, artifacts: "${id}-${token}.tar.xz"
            // skip junit output for basic, which isn't native to kola so has a
            // different layout; we can simplify this once
            // https://github.com/coreos/coreos-assembler/pull/3652 merges
            if (id.contains('basic')) {
                continue
            }
            shwrap("cd ${cosaDir} && cosa shell -- /usr/lib/coreos-assembler/kola-junit --classname ${id} --koladir ${outputDir}/${id} --output - > ${env.WORKSPACE}/${id}-${token}.xml || :")
            junit allowEmptyResults: true, skipMarkingBuildUnstable: true, skipPublishingChecks: true, testResults: "${id}-${token}.xml"
        }
    }
}


def kolaTestIso2(params = [:]) {
    def cosaDir = utils.getCosaDir(params);
    def extraArgs = params.get('extraArgs', "");
    def marker = params.get('marker', "");


    if (params['skipUEFI']) {
        extraArgs += " --denylist-test *.uefi*"
    }
    if (params['skipSecureBoot']) {
        extraArgs += " --denylist-test *.uefi-secure"
    }
    // Define a unique token to be added to the file name uploads
    // Prevents multiple runs overwriting same filename in archiveArtifacts
    def token = shwrapCapture("uuidgen | cut -f1 -d-")

    // Create a unique output directory for this run of kola
    def outputDir = shwrapCapture("cd ${cosaDir} && cosa shell -- mktemp -d ${cosaDir}/tmp/kola-XXXXX")

    def id = marker == "" ? "kola-testiso" : "kola-testiso-${marker}"

    // We add --inst-insecure here since in CI and in our build pipeline
    // the signatures for the metal images won't have been created yet.
    try {
        shwrap("cd ${cosaDir} && cosa kola testiso --inst-insecure ${extraArgs} --output-dir ${outputDir}/${id}")
    } finally {
        shwrap("cd ${cosaDir} && cosa shell -- tar -C ${outputDir} -c --xz ${id} > ${env.WORKSPACE}/${id}-${token}.tar.xz || :")
        archiveArtifacts allowEmptyArchive: true, artifacts: "${id}-${token}.tar.xz"
        shwrap("cd ${cosaDir} && cosa shell -- /usr/lib/coreos-assembler/kola-junit --classname ${id} --koladir ${outputDir}/${id} --output - > ${env.WORKSPACE}/${id}-${token}.xml || :")
        junit allowEmptyResults: true, skipMarkingBuildUnstable: true, skipPublishingChecks: true, testResults: "${id}-${token}.xml"
    }
}
