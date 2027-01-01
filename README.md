Role Name
=========

A brief description of the role goes here.

Requirements
------------

Any pre-requisites that may not be covered by Ansible itself or the role should be mentioned here. For instance, if the role uses the EC2 module, it may be a good idea to mention in this section that the boto package is required.

Role Variables
--------------

A description of the settable variables for this role should go here, including any variables that are in defaults/main.yml, vars/main.yml, and any variables that can/should be set via parameters to the role. Any variables that are read from other roles and/or the global scope (ie. hostvars, group vars, etc.) should be mentioned here as well.

### Codex skills

Put shared skills in the role's `files/codex/skills/` directory, with one
folder per skill, such as `files/codex/skills/review/SKILL.md`. Set
`configure_codex_skills: true` in the inventory group for your Codex instances.
The flag defaults to `false` and works independently of `install_codex`,
including when `modify_config: true`.

The role mirrors the source directory to `codex_skills_dir`, which defaults to
`{{ hermes_service_home }}/.agents/skills`. The source is authoritative. Files
added directly to the destination are removed unless they also exist in the
source. The role sets ownership to `codex_user` and `codex_group`.

Before running the playbook, verify that `rsync --version` works on the Ansible
controller. If the account running Ansible cannot use sudo on the controller,
have an administrator install `rsync` there beforehand. The controller also
needs the `ansible.posix` collection.

The role installs `rsync` on managed hosts and attempts to install it on the
controller if it is missing. When syncing over SSH with privilege escalation,
rsync requires passwordless sudo on the managed hosts.

Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: username.rolename, x: 42 }

License
-------

BSD

Author Information
------------------

An optional section for the role authors to include contact information, or a website (HTML is not allowed).
