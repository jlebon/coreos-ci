cosaPod(kvm: false) {
    withBuilder(arch: "aarch64") {
        builderSh("arch")
    }
}

def withBuilder(params = [:], Closure body) {
    def arch = params['arch']
    def image = "quay.io/coreos-assembler/coreos-assembler:latest"
    if (params['image']) {
        image = params['image']
    }
    def currentArch = shwrapCapture("cosa basearch")
    if (arch == currentArch) {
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
