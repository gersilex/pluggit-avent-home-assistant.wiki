# Open / Close Bypass
      service: modbus.write_register
      data:
        address: 212
        hub: Pluggit
        value:
          - 0 for close / 255 for open
          - 0