---
title: "Tips: Ansible"
date: 2025-08-13
modified: 2026-11-01T16:40:12
categories: infrastructure
tags: configuration management, ansible, tips
type: docs
draft: false
sidebar:
  open: true
---

# Main Header

This article is to collect some reminders of certain Ansible syntax/techniques that I have sometimes forgotten.
This article is neither an introduction to Ansible, nor an apologia/panegyric/paean for Ansible, nor a replacement for the project's (unusually good) [documentation][1].

1. Run a playbook vs. Run an ad-hoc command:
    ```console
    $ ansible-playbook main.yml -i inventory/my-inv-file -K -l <some_hostname_or_inventory_group>
    $ ansible all -i inventory/my-inv-file -K <some_hostname_or_inventory_group> -m ansible.builtin.shell --args "uname -a"
    ````

1. Show the [`ansible_facts`](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_vars_facts.html#vars-and-facts) for a single host as an ad-hoc one-liner:
    ```console
    $  ansible all -i ./inventory/inv -l <hostname> -m ansible.builtin.gather_facts
    ```

1. There are lots of different ways to have Ansible Playbooks run commands, include various different syntaxes for the same Ansible module in some cases. Mostly the other forms for the `command` module are syntactic sugar, so I try to limit myself to this.
    ```yaml
    - name: an example of the command module
      ansible.builtin.command:
        argv:
          - /path/to/binary
          - --option
          - --option-with-value=foo
      when:
        - some_condition
        - not some_other_condition
      register: example_task
    ```

1. Another approach that I commonly use is the `shell` module. This is for when I want pipes, (file) redirects, and other shell niceties.
    ```yaml
    - name: an example of the shell module
      ansible.builtin.shell: echo foo | tee this_gets_overwritten.txt >> this_gets_appended_to.txt
      args:
        executable: bash
    ```

## Conditionals

1. For a task, check for group membership; `'group_name'` can be a string literal or a variable. Note that providing a list to the `when:` implies a logical `and` (i.e. they all must be true).
    ```yaml
    - name: conditional task
      ansible.builtin.command:
        cmd: echo "I _am_ in group: {{ item }} and _either_ (in foo or not in bar)"

      with_items:
        - server
      when:
        - inventory_hostname in groups[item]
        - inventory_hostname in groups['foo'] or not(inventory_hostname in groups['bar'])
      register: conditional_task
    ```

1. For the above task, show its output:
    ```yaml
    - name: Show the conditional task's output
      ansible.builtin.debug:
        msg: "{{ conditional_task.results[0].stdout_lines }}"
      when:
        - conditional_task.changed
    ```

1. Check whether a file exists, do something if it does:

    ```yaml
    - name: "Determine whether log2ram.lograte exists in a subdir"
      ansible.builtin.stat:
        path: /path/to/somefile
        get_checksum: no
      register: path_to_somefile

    - name: Do something when /path/to/somefile exists
      ansible.builtin.command:
        argv:
          - echo
          - "/path/to/somefile exists"
      when:
        - path_to_somefile.stat.exists
    ```

## `ansible.cfg`

See [Ansible Configuration Settings](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html) for reference material.

* `callback_result_format = yaml`: much more comprehensible output
* `DEFAULT_MANAGED_STR = Ansible managed: {file} modified on %Y-%m-%d %H:%M:%S by {uid}` [replaces `ansible_managed`](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html#default-managed-str).

## See Also

* Special Variables: https://docs.ansible.com/ansible/latest/reference_appendices/special_variables.html
* `ansible.builtin.command`: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/command_module.html#notes
* `ansible.builtin.shell`: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/shell_module.html#notes
* [Ansible documentation][1]

[1]: https://docs.ansible.com
