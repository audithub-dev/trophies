# Coop Lima mounts could share an unintended host directory

Found with Scout, AuditHub’s AI security agent.

On macOS, Coop uses Lima to run coding agents in virtual machines. A developer can share a host directory with the agent through a live mount. Coop recorded the selected path in Lima’s YAML configuration. If someone else controlled part of that path, they could choose a directory name that Lima would interpret as an additional mount.

In Coop 0.6.3, `inject_mounts` built each writable mount entry by formatting the host and guest paths directly into YAML.

```rust
let _ = write!(
    mount_yaml,
    "- location: \"{}\"\n  mountPoint: \"{}\"\n  writable: true\n",
    m.host_path.display(),
    m.guest_path,
);
```

The quotes around the placeholders belonged to the template. Rust’s `display()` produced the path as text, leaving any YAML punctuation in the directory name for Lima to interpret. Resolving the path on the host established which directory existed, but Coop still needed to encode that name as one YAML value. [Coop 0.6.3 source](https://github.com/trailofbits/coop/blob/79702f7bbdd38b98719c6eccca950fed403bbebe/src/lima.rs#L1349-L1354)

The guest could then read and change files in a second host directory that the developer had never selected, within the limits of the developer’s permissions. The reporter confirmed this by reading a marker from a separate test directory and creating a file there from inside the guest.

Coop 0.7.0 encodes each path as a single YAML value. Lima keeps the mount configuration for an existing VM, so developers who created one with an attacker-influenced path need to recreate it after upgrading. [Trail of Bits advisory GHSA-c424-8mvf-m5x9](https://github.com/trailofbits/coop/security/advisories/GHSA-c424-8mvf-m5x9)
