buildPod2(arch: "x86_64") {
    builderSh("arch")
}

buildPod2(arch: "aarch64") {
    builderSh("arch")
}

def buildPod2(params = [:], Closure body) {
    def arch = params['arch']
    if (arch == 'x86_64') {
        buildPod(params) {
            body()
        }
    } else {
        // XXX: should use buildroot image here, but it's not multi-arch yet
        // but we don't use cosa instead to verify that it all works fine on a non-cosa image
        params['image'] = params.get('image', "quay.io/fedora/fedora:38".toString());
        cosaPod(kvm: false, cpu: "0.5", image: "quay.io/jlebon/coreos-assembler:init-fix-x86_64") {
            withBuilder(params) {
                body()
            }
        }
    }
}

def withBuilder(params = [:], Closure body) {
    def arch = params['arch']
    def image = "quay.io/coreos-assembler/coreos-assembler:latest"
    if (params['image']) {
        image = params['image']
    }
    if (arch == 'x86_64') {
        body()
    } else {
        withPodmanRemote(remoteHost: "coreos-${arch}-builder-host",
                         remoteUid:  "coreos-${arch}-builder-uid",
                         sshKey:     "coreos-${arch}-builder-sshkey") {
            def session = shwrapCapture("""
            cosa remote-session create --expiration 5m --image ${image} --workdir ${env.WORKSPACE}
            """)
            withEnv(["COREOS_ASSEMBLER_REMOTE_SESSION=${session}"]) {
                body()
            }
        }
    }
}

def builderSh(cmds) {
    if (env.COREOS_ASSEMBLER_REMOTE_SESSION) {
        sh("""
            set +x
            podman exec -i \${COREOS_ASSEMBLER_REMOTE_SESSION} bash -xeuo pipefail << 'BUILDERSH_EOF'
            ${cmds}
BUILDERSH_EOF
        """)
    } else {
        shwrap(cmds)
    }
}
