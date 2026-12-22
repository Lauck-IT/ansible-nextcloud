# Testing the role with Molecule

The role is tested with [Molecule](https://ansible.readthedocs.io/projects/molecule/) using the Docker driver. Two containers are created (AlmaLinux 9 and 10, see [molecule/default/molecule.yml](molecule/default/molecule.yml)), the role is applied to them and the testinfra tests in [molecule/default/tests/test_nextcloud.py](molecule/default/tests/test_nextcloud.py) are run.

## 1. Prepare a test server

Molecule needs a Linux host with Docker. Use a Linux VM, a cloud instance, or WSL2 on Windows (with Docker Desktop's WSL integration or Docker installed inside WSL). The examples below assume AlmaLinux/RHEL 9+; on Debian/Ubuntu use `apt` instead.

Minimum: 2 CPUs, 4 GB RAM, 20 GB disk (the MariaDB and PHP installs are heavy, two containers run in parallel).

### Install Docker

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"   # log out and in again afterwards
docker run --rm hello-world       # verify
```

### Install Python and Molecule

```bash
sudo dnf install -y python3 python3-pip git
python3 -m venv ~/molecule-venv
source ~/molecule-venv/bin/activate
pip install --upgrade pip
pip install molecule "molecule-plugins[docker]" ansible-core ansible-lint yamllint pytest pytest-testinfra
```

Check the install:

```bash
molecule --version
ansible --version
```

The role requires Ansible >= 2.16 and the `community.general` collection:

```bash
ansible-galaxy collection install community.general
```

## 2. Get the code

The converge playbook refers to the role as `rbicker.nextcloud`, so the directory Molecule runs from must be resolvable under that name. Clone into a folder with that name:

```bash
git clone https://github.com/Lauck-IT/ansible-nextcloud.git rbicker.nextcloud
cd rbicker.nextcloud
```

## 3. Run the tests

Full cycle (create, converge, idempotence, verify, destroy):

```bash
molecule test
```

Run only one platform:

```bash
molecule test --platform-name test-nextcloud-alma10
```

### Iterating during development

Keep the containers between runs instead of rebuilding them each time:

```bash
molecule create                 # start the containers
molecule converge               # apply the role (repeat after each change)
molecule verify                 # run the testinfra tests
molecule login -h test-nextcloud-alma9   # shell into a container
molecule destroy                # remove the containers
```

While the containers are up, Nextcloud is reachable from the test server at `https://localhost:4430` (Alma 9) and `https://localhost:4431` (Alma 10). The certificate is self-signed, use `curl -k`. HTTP on ports 8000 / 8001 redirects to HTTPS.

## 4. Test variables

The role is configured for the test in [molecule/default/converge.yml](molecule/default/converge.yml) (PHP version, MariaDB version, admin credentials, domain). Change them there to test other combinations.

## 5. Troubleshooting

| Problem | Fix |
| --- | --- |
| `permission denied` on the Docker socket | Your user is not in the `docker` group, or you did not log in again after adding it. |
| `Failed to find driver docker` | Install the Docker driver: `pip install molecule molecule-plugins[docker]`. Verify Docker itself with `docker info` and the plugin with `molecule drivers`. |
| systemd does not start in the container | The containers mount `/sys/fs/cgroup` read-only and use `/sbin/init`. On cgroup v2 hosts you may need to add `privileged: true` or `cgroupns_mode: host` to the platform in `molecule.yml`. |
| `role 'rbicker.nextcloud' not found` | The checkout directory is not named `rbicker.nextcloud` (see step 2). |
| `lint` is ignored / `Invalid keys` error | The `lint:` section in `molecule.yml` is only used by Molecule < 3. With newer versions run `yamllint .` and `ansible-lint` manually. |
| `Cannot import testinfra` | Install `pytest-testinfra` in the same virtualenv. |
| Ports 8000/4430 already in use | Change `published_ports` in `molecule.yml`. |
| Package not found (e.g. `php-imap`) on Alma 10 | The Remi repository may not ship the package for that PHP stream yet, adjust the package list in `tasks/main.yml`. |

## 6. CI

The same tests run on every push through [.github/workflows/molecule.yml](.github/workflows/molecule.yml).
