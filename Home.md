Initially created by [Smartzeug](https://www.youtube.com/channel/UC9GhECy9pXpEnzedm_w07wA) for his [Youtube series on Home Assistant](https://www.youtube.com/watch?v=g7-UNtsiipQ&list=PLPPAX6WUvrY-W05HuA36E0DyCD7Px9xv6)

Please help out by adding more registers or even making this a custom component.

## TODOs

- [x] Add the working example from Smartzeug
- [ ] Add all known addresses from the official docs
- [ ] [Create a HACS Custom Component](https://github.com/Tapematch/home-assistant-solaredge-modbus/tree/master/custom_components/solaredge_modbus)

## Usage

### configuration.yaml

```yaml
modbus:
  name: pluggit 
  type: tcp
  host: IP_ADDRESS_OF_VENTILLATION_UNIT
  port: 502
  sensors:
    - name: Outdoor_T1 
      slave: 1
      address: 133 
      unit_of_measurement: °C
      count: 2
      data_type: float32

    - name: Supply_T2 
      slave: 1
      address: 135 
      unit_of_measurement: °C
      count: 2
      data_type: float32

    - name: Extract_T3 
      slave: 1
      address: 137 
      unit_of_measurement: °C
      count: 2
      data_type: float32

    - name: Exhaust_T4 
      slave: 1
      address: 139 
      unit_of_measurement: °C
      count: 2
      data_type: float32

    - name: RoomTemp_WirelesRemote_T5
      slave: 1
      address: 141 
      unit_of_measurement: °C
      count: 2
      data_type: float32

    - name: Bypass_State
      slave: 1
      address: 198
      unit_of_measurement: status 
      count: 1
      data_type: uint32

    - name: Bypass_State_REQ
      slave: 1
      address: 168
      unit_of_measurement: Register_Value 
      count: 1
      data_type: uint32

    - name: Bypass_remaining_time
      slave: 1
      address: 264
      unit_of_measurement: minutes 
      count: 1
      data_type: uint32

    - name: Fan_Level
      slave: 1
      address: 323
      unit_of_measurement: Step 
      count: 2
      data_type: uint32

    - name: Fan1_Speed
      slave: 1
      address: 101 
      unit_of_measurement: rpm 
      count: 2
      data_type: float32

    - name: Fan2_Speed
      slave: 1
      address: 103 
      unit_of_measurement: rpm 
      count: 2
      data_type: float32
      
    - name: Filter_Remaining_Time
      slave: 1
      address: 553 
      unit_of_measurement: days 
      count: 2
      data_type: uint32
```

### Service Calls to Control the Unit

```yaml

```

Many more addresses (registers) can be taken from the offical docs of Pluggit: http://www.pluggit.com/fileserver/files/1413/609560454939420/21_08_2015_pluggit_uvc_controller_modbus_tcp_ip.pdf

Please feel free to add more things here. This is a Wiki for a reason!