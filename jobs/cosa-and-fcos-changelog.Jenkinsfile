cosaPod(cpu: "0.1", memory: "256Mi", serviceAccount: "jenkins", kvm: false) {
timeout(time: 150, unit: 'MINUTES') {
try {
    changelog("https://github.com/coreos/coreos-assembler", "57af59294d58", "5432c511")
    changelog("https://github.com/coreos/fedora-coreos-config", "898bf23a6726", "712471ce")
    currentBuild.result = 'SUCCESS'
} catch (e) {
    currentBuild.result = 'FAILURE'
    throw e
}}} // cosaPod, timeout, and try finish here
