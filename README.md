andrewrothstein.bash
=========
![Build Status](https://github.com/andrewrothstein/ansible-bash/actions/workflows/build.yml/badge.svg)

Installs [Bash](https://www.gnu.org/software/bash/)

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.bash
  src: https://github.com/andrewrothstein/ansible-bash.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-bash/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.bash
```

Requirements
------------

See [meta/main.yml](meta/main.yml)

On Alpine and Arch Linux, `ansible.builtin.package` runs the
`community.general.apk` and `community.general.pacman` modules. The
`community.general` collection is not part of `ansible-core`; the `ansible`
package includes it. If you install only `ansible-core`, install the
collection before you run the role:

```sh
ansible-galaxy collection install community.general
```

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.bash
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
