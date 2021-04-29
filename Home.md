ubuntu 20.04
https://medium.com/@tlhakhan/ubuntu-server-20-04-autoinstall-2e5f772b655a

https://cdimage.ubuntu.com/ubuntu-legacy-server/releases/20.04.1/release/




#cloud-config

autoinstall:

  version: 1

  interactive-sections:

    - network

  locale: en_US

  keyboard:

    layout: en

    variant: us

  storage:

    config:

      - id: disk0

        type: disk

        ptable: gpt

        wipe: superblock

        grub_device: true

        match:

          size: largest

      - id: biosboot-part

        type: partition

        device: disk0

        size: 1MB

        flag: bios_grub

      - id: boot-part

        type: partition

        device: disk0

        size: 512MB

        flag: boot

      - id: pv0

        type: partition

        device: disk0

        size: -1

      - id: boot-fs

        type: format

        fstype: ext4

        volume: boot-part

      - id: vg0

        name: rootvg

        type: lvm_volgroup

        devices:

          - pv0

      - id: root-part

        name: rootlv

        type: lvm_partition

        volgroup: vg0

        size: 4G

      - id: root-fs

        name: storage

        type: format

        fstype: ext4

        volume: root-part

      - id: boot-mount

        type: mount

        path: /boot

        device: boot-fs

      - id: root-mount

        type: mount

        path: /

        device: root-fs

  ssh:

    install-server: true

    allow-pw: false

  late-commands:

    - sed -i.bak 's/^\(GRUB_CMDLINE_LINUX=.*\)"$/\1 net.ifnames=0 biosdevname=0"/g' /target/etc/default/grub

    - curtin in-target --target=/target -- update-grub2

  user-data:

    disable_root: false



# vim: set et nu nobomb fenc=utf8 ft=yaml ff=unix sw=2 ts=2:

