sa_falco
========

[![Build Status](https://github.com/softasap/sa_falco/workflows/CI/badge.svg?event=push)](https://github.com/softasap/sa_falco/actions?query=workflow%3ACI)

Installs [Falco](https://falco.org/), the cloud native runtime security tool
for Linux, from the official falcosecurity package repositories and runs it
as a systemd service. By default the role pins the **modern eBPF driver**
(no kernel compilation, requires kernel >= 5.8 with BTF — all supported
platform kernels qualify); switch to `kmod` via `falco_driver_choice`
if you need the classic kernel module (falcoctl then builds/downloads it).

Supported platforms: Ubuntu (jammy, noble), Debian (bookworm, trixie),
Rocky Linux 9 — falco packages from `download.falco.org/packages`
(the legacy `dl.bintray.com` repositories were shut down, and the old
`3672BA8F` GPG key was revoked in the December 2025 key rotation; the role
now uses the current `falcosecurity-packages.asc` key). Alpine/musl is
intentionally NOT supported: falco requires glibc >= 2.28 and a kernel
driver, and upstream ships no musl packages.

Example of usage:

Simple

```YAML

     - {
         role: "sa_falco",
         falco_root_config_template: templates/falco.yml.j2
       }


```

Advanced

```YAML

roles:
     - {
         role: "sa_falco",
         falco_root_config_template: templates/falco.yml.j2,
         falco_driver_choice: "modern_ebpf", # or "kmod"
         falcoctl_enabled: "no"              # automatic ruleset updates
       }


```

Role variables (defaults, see `defaults/main.yml`):

| Variable | Default | Purpose |
|----------|---------|---------|
| `falco_root_config_template` | `templates/falco.yml.j2` | falco.yaml deployed to `/etc/falco/falco.yaml` (use your own template to customize) |
| `falco_driver_choice` | `modern_ebpf` | Kernel driver: `modern_ebpf` (no compilation) or `kmod` (falcoctl build/download) |
| `falcoctl_enabled` | `"no"` | `yes` enables the falcoctl automatic ruleset-update service |

In containers (`docker_test` defined) the service and driver tasks are
skipped — containers share the host kernel, which must never be touched.

Using with prometheus exporter
------------------------------

You can install also prometheus exporter for the tool as a part of  https://github.com/softasap/sa-prometheus-exporters ,
but in this scenario you will you will need go configure gRPC api using keys, as described below


Enabling gRPC APIs
------------------

### Configuration
The Falco gRPC server and the Falco gRPC Outputs APIs are not enabled by default.

To enable them, edit the falco.yaml Falco configuration file. A sample Falco configuration file is given below:

```yaml
# gRPC server configuration.
# The gRPC server is secure by default (mutual TLS) so you need to generate certificates and update their paths here.
# By default the gRPC server is off.
# You can configure the address to bind and expose it.
# By modifying the threadiness configuration you can fine-tune the number of threads (and context) it will use.

grpc:
  enabled: true
  bind_address: "0.0.0.0:5060"
  threadiness: 8
  private_key: "/tmp/server.key"
  cert_chain: "/tmp/server.crt"
  root_certs: "/tmp/ca.crt"

```
As you can see, binding to a network address requires you to generate and specify a set of TLS certificates as show in the next section.

Alternatively, if you want something simpler, you can tell Falco to bind the gRPC server to a local unix socket, 
this does not require you to generate certificates for mTLS but also comes without any authentication mechanism.

```yaml
# gRPC server using an unix socket
grpc:
  enabled: true
  bind_address: "unix:///var/run/falco.sock"
  threadiness: 8
```

Now, remember to enable the services you need, otherwise the gRPC server won’t expose anything, for the outputs use:

```yaml
# gRPC output service.
# By default it is off.
# By enabling this all the output events will be kept in memory until you read them with a gRPC client.
grpc_output:
  enabled: true
```

### Certificates

When configured to bind to a network address, the Falco gRPC server works only with mutual TLS by design. Therefore, you have to generate the certificates and update the paths in the above configuration.

Note: Ensure that you configure the -passin, -passout, and -subj flags according to your settings.

Generate valid CA
Run the following command:

```sh
$ openssl genrsa -passout pass:1234 -des3 -out ca.key 4096
$ openssl req -passin pass:1234 -new -x509 -days 365 -key ca.key -out ca.crt -subj  "/C=SP/ST=Italy/L=Ornavasso/O=Test/OU=Test/CN=Root CA"
```

Generate valid Server Key/Cert

Run the following command:

```sh
$ openssl genrsa -passout pass:1234 -des3 -out server.key 4096
$ openssl req -passin pass:1234 -new -key server.key -out server.csr -subj  "/C=SP/ST=Italy/L=Ornavasso/O=Test/OU=Server/CN=localhost"
$ openssl x509 -req -passin pass:1234 -days 365 -in server.csr -CA ca.crt -CAkey ca.key -set_serial 01 -out server.crt
```

Remove passphrase from the Server Key

Run the following command:

```sh
$ openssl rsa -passin pass:1234 -in server.key -out server.key
```

Generate valid Client Key/Cert

```
$ openssl genrsa -passout pass:1234 -des3 -out client.key 4096
$ openssl req -passin pass:1234 -new -key client.key -out client.csr -subj  "/C=SP/ST=Italy/L=Ornavasso/O=Test/OU=Client/CN=localhost"
$ openssl x509 -req -passin pass:1234 -days 365 -in client.csr -CA ca.crt -CAkey ca.key -set_serial 01 -out client.crt
```

Remove passphrase from Client Key

Run the following command:

```
$ openssl rsa -passin pass:1234 -in client.key -out client.key
```

### Usage
When the configuration is complete, Falco is ready to expose its gRPC server and its Outputs APIs.

To do so, simply run Falco. For example:

```sh
$ falco -c falco.yaml -r rules/falco_rules.yaml -r rules/falco_rules.local.yaml -r rules/k8s_audit_rules.yaml
```




Usage with ansible galaxy workflow
----------------------------------

If you installed the `sa_falco` role using the command


`
   ansible-galaxy install softasap.sa_falco
`

the role will be available in the folder `roles/softasap.sa_falco`
(with older galaxy clients: `library/softasap.sa_falco`).
Please adjust the path accordingly.

```YAML

     - {
         role: "softasap.sa_falco"
       }

```


Testing (molecule)
------------------

Tests run through the repo Poetry environment (molecule 25.1.0, ansible 2.18.x):

```
poetry install
make molecule-libvirt    # full cycle: ubuntu2404, debian13, rocky9 (KVM/libvirt)
make molecule-docker     # full cycle: geerlingguy ubuntu2404 + ubuntu2604 containers
```

The libvirt (default) scenario verifies package install, config/rules
layout and that the falco service is running with the modern eBPF driver
loaded. The docker scenario is what GitHub Actions runs (no KVM on
runners); it checks package + config + version only — containers share
the host kernel, so service and driver tasks are skipped there.

CI/CD
-----

`.github/workflows/ci.yml` lints (yamllint + ansible-lint, via the Poetry env)
and runs the docker molecule scenario on pushes to master/develop and PRs.
`.github/workflows/release.yml` imports the role into Ansible Galaxy on
version tags — it needs the `GALAXY_API_KEY` repository secret
(sync with `make galaxy-secret`).

Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html
