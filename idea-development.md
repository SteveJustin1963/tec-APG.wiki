 
 
  

# functional

```
      +HV (100–200V)
        |
        R_charge (10k–100kΩ)
        |
        C_storage (100pF–10nF)
        |
Avalanche Transistor (Collector)
        |
Emitter ── Ground
        |
Trigger ── Optocoupler/MOSFET Driver ── Z80 GPIO
```
 
# function block
 
```plaintext
+------------------------------------------------------------+
|                        Z80 SBC                             |
|  +-------------------------------+                        |
|  | CTC Timer (0x03, 0x04)        |   +------------------+ |
|  | - Controls pulse timing       |   | Digital Potentiometer |
|  | - Triggers pulse event        |   | (MCP4131, 8-bit SPI)  |
|  +-------------------------------+   | - Adjusts frequency  |
|  | SPI Interface (0x05, 0x06, 0x07) | - Adjusts pulse width |
|  | - Sends commands to digipot     |   +------------------+ |
|  +-------------------------------+                        |
|  | GPIO Output (0x02)            |   +--------------------+ |
|  | - Sends trigger pulse         |   |  555 Timer One-Shot |
|  +-------------------------------+   |  - Generates short  |
|                                       |    trigger pulse    |
|                                       +--------------------+ |
+------------------------------------------------------------+
            │
            │
            ▼
+------------------------------------------------------------+
|                    555 Timer One-Shot Circuit              |
|  - Converts GPIO trigger into a precise short pulse        |
|  - Pulse width determined by R & C values                 |
|  - Prevents false triggering                              |
+------------------------------------------------------------+
            │
            │
            ▼
+------------------------------------------------------------+
|                      Optocoupler (4N35)                   |
|  - Electrically isolates Z80 from high-voltage section     |
|  - Translates low-voltage pulse to HV trigger signal       |
+------------------------------------------------------------+
            │
            │
            ▼
+------------------------------------------------------------+
|                     MOSFET Driver (TC4420)                |
|  - Boosts trigger signal from optocoupler                 |
|  - Ensures fast switching to drive avalanche transistor    |
+------------------------------------------------------------+
            │
            │
            ▼
+------------------------------------------------------------+
|                 Avalanche Transistor Circuit              |
|  - Uses a high-speed NPN transistor (ZTX415)              |
|  - C_storage charges via R_charge from HV supply          |
|  - When triggered, rapid breakdown generates HV pulse     |
|  - Pulse duration controlled by capacitance               |
+------------------------------------------------------------+
            │
            │
            ▼
+------------------------------------------------------------+
|                  High Voltage (100V - 200V)               |
|  - Provides energy for avalanche breakdown                |
|  - Isolated from Z80 SBC for safety                       |
+------------------------------------------------------------+
```

  
# circuit blocks

 
```plaintext
                          +5V
                           │
         +-----------------┴----------------+
         │            Z80 SBC (CPU)         │
         │                                  │
         │  GPIO_TRIGGER_PORT (0x02) ───────┼───────────┐
         │                                  │           │
         │  SPI_CS  (0x05) ───────────────┐ │           │
         │  SPI_MOSI (0x06) ───────────┐  │ │           │
         │  SPI_CLK  (0x07) ───────────┘  │ │           │
         +---------------------------------+ │
                                           │
        +----------------+                 │
        | Digital Pot    | (MCP4131)       │
        | 8-bit, SPI     |                 │
        |---------------+                  │
        | Wiper (Vout)   |─────────────────┘
        +----------------+

        +----------------------------------+
        │  CTC TIMER (Z80)                │
        │  CH1 = Pulse ON Timer (0x03)    │
        │  CH2 = Pulse OFF Timer (0x04)   │
        +----------------------------------+

        +----------------------------------+
        │  555 Timer (Monostable Mode)    │
        │                                  │
        │  +5V ────────┬──────────┬───[8] VCC
        │              │          │
        │             [10kΩ]      │
        │              │         [4] RESET
        │ Z80 GPIO ────┤[2] TRIG │
        │              │         │
        │              │        [5] CV (Cap to GND)
        │              │         │
        │              │        [3] OUTPUT ───────────┐
        │              │         │                    │
        │              │        [6] THR ───┐         │
        │              │                    │         │
        │              └────────[C]─────────┘         │
        │                (Timing Cap)                 │
        │                                             │
        +---------------------------------------------+

        +----------------------------------+
        │  Optocoupler (4N35 / PC817)      │
        │                                  │
        │  Anode (+5V) ───[1kΩ]───────┐    │
        │                             │    │
        │  Cathode (Input) ──── 555 ──┴────┼────────┐
        │                                  │        │
        │  Transistor Collector ────┐      │        │
        │                           │      │        │
        │  Transistor Emitter ─── GND      │        │
        +----------------------------------+        │
                                                   │
        +------------------------------------------│--+
        │  MOSFET Driver (TC4420)                  │  |
        │                                          │  |
        │  Gate ─────────── Optocoupler Output    │  |
        │  Source ──────── GND                    │  |
        │  Drain ─────────+ HV Trigger Signal     │  |
        +------------------------------------------+  |
                                                      │
        +---------------------------------------------│--+
        │  Avalanche Transistor Circuit (HV Pulse)   │  |
        │                                            │  |
        │  +HV (100-200V) ────────┐                  │  |
        │                          │                 │  |
        │  R_charge (10k-100kΩ) ───┤                 │  |
        │                          │                 │  |
        │  C_storage (100pF-10nF) ─┴──┐              │  |
        │                            │              │  |
        │  Avalanche Transistor (ZTX415)            │  |
        │       ┌──────────────┐                    │  |
        │       │  Collector    │───────────────────┘  |
        │       │  Base (Trigger)│────── MOSFET Drain  |
        │       │  Emitter      │────── GND           |
        │       └──────────────┘                      |
        +---------------------------------------------+
```

 
 

# I/O Port Assignments


### **🔹 Explanation of Bit Masking on a Single I/O Port**
Using a **bit mask** allows us to store multiple **control signals** in a **single 8-bit I/O port** (0x01). Each **bit in the byte** represents a different function. 

---

### **🔹 Bit Assignments for the I/O Port (0x01)**

| **Bit #** | **Hex Mask** | **Function** | **Purpose** |
|------|------------|---------------------|-----------------------------|
| **Bit 0** | `0x01` (0000 0001) | **BIT_TRIGGER** | Triggers the **555 Timer One-Shot** |
| **Bit 1** | `0x02` (0000 0010) | **BIT_SPI_CS** | Controls **SPI Chip Select (CS)** |
| **Bit 2** | `0x04` (0000 0100) | **BIT_SPI_MOSI** | Sends **SPI Data Out (MOSI)** |
| **Bit 3** | `0x08` (0000 1000) | **BIT_SPI_CLK** | Sends **SPI Clock (SCK)** |
| **Bit 4** | `0x10` (0001 0000) | **BIT_CTC_ON** | Controls **CTC Timer Pulse ON (Width)** |
| **Bit 5** | `0x20` (0010 0000) | **BIT_CTC_OFF** | Controls **CTC Timer Pulse OFF (Frequency)** |
| **Bit 6** | `0x40` (0100 0000) | **(Unused, Reserved)** | Reserved for future use |
| **Bit 7** | `0x80` (1000 0000) | **(Unused, Reserved)** | Reserved for future use |

---





# sudo code first look

```
# TEC-APG v2 - Optimized I/O Bit-Masked Control
# Uses a single I/O port (0x01) and manipulates bits for control functions

# ---------------------- DEFINE CONSTANTS ---------------------- #
DEFINE IO_PORT         = 0x01   # Single I/O port for all control signals

# Bit masks for individual functions
DEFINE BIT_TRIGGER     = 0x01   # GPIO_TRIGGER (555 Timer One-Shot)
DEFINE BIT_SPI_CS      = 0x02   # SPI Chip Select
DEFINE BIT_SPI_MOSI    = 0x04   # SPI Data Out
DEFINE BIT_SPI_CLK     = 0x08   # SPI Clock
DEFINE BIT_CTC_ON      = 0x10   # CTC_PULSE_ON (Pulse Width)
DEFINE BIT_CTC_OFF     = 0x20   # CTC_PULSE_OFF (Pulse Frequency)

# ---------------------- DECLARE VARIABLES ---------------------- #
DECLARE INTEGER io_state = 0x00   # Stores the current state of the I/O port
DECLARE INTEGER pulse_frequency = 1000  # Default frequency (Hz)
DECLARE INTEGER pulse_width     = 100   # Default pulse width (µs)
DECLARE INTEGER user_input_freq  # User input for frequency
DECLARE INTEGER user_input_width # User input for width

# ---------------------- INITIALIZATION ---------------------- #
FUNCTION INITIALIZE():
    io_state = 0x00         # Clear all control bits
    OUTPUT(IO_PORT, io_state) # Initialize I/O port

# ---------------------- MAIN LOOP ---------------------- #
FUNCTION MAIN_LOOP():
    WHILE TRUE:
        # Adjust Pulse Frequency using Digital Potentiometer
        IF BUTTON_PRESSED(FREQ_BUTTON):
            user_input_freq = READ_INPUT()
            IF user_input_freq > 65535:
                user_input_freq = 65535
            pulse_frequency = user_input_freq

        # Adjust Pulse Width using Digital Potentiometer
        IF BUTTON_PRESSED(WIDTH_BUTTON):
            user_input_width = READ_INPUT()
            IF user_input_width > 65535:
                user_input_width = 65535
            pulse_width = user_input_width

        # Trigger a Single Pulse
        TRIGGER_PULSE()

        # SPI Communication with Digital Potentiometer
        SET_DIGIPOT(pulse_width, pulse_frequency)

        # Wait for next event
        WAIT_FOR_INTERRUPT()

# ---------------------- TRIGGER PULSE FUNCTION ---------------------- #
FUNCTION TRIGGER_PULSE():
    io_state = io_state | BIT_TRIGGER  # Set BIT_TRIGGER HIGH
    OUTPUT(IO_PORT, io_state)          # Send command to I/O port

    CALL SHORT_DELAY                   # Maintain pulse for a brief period

    io_state = io_state & ~BIT_TRIGGER # Clear BIT_TRIGGER (LOW)
    OUTPUT(IO_PORT, io_state)          # Send updated state to I/O port

# ---------------------- SPI WRITE FUNCTION ---------------------- #
FUNCTION SET_DIGIPOT(width, frequency):
    io_state = io_state & ~BIT_SPI_CS   # Activate SPI_CS (LOW)
    OUTPUT(IO_PORT, io_state)

    SEND_SPI_BYTE(width)                 # Send pulse width setting
    SEND_SPI_BYTE(frequency)              # Send frequency setting

    io_state = io_state | BIT_SPI_CS    # Deactivate SPI_CS (HIGH)
    OUTPUT(IO_PORT, io_state)

# ---------------------- SEND SPI BYTE FUNCTION ---------------------- #
FUNCTION SEND_SPI_BYTE(DATA_BYTE):
    INTEGER BIT_INDEX
    FOR BIT_INDEX = 7 TO 0:
        io_state = io_state & ~BIT_SPI_CLK  # Set SPI_CLK LOW
        OUTPUT(IO_PORT, io_state)

        IF (DATA_BYTE & (1 << BIT_INDEX)) != 0:
            io_state = io_state | BIT_SPI_MOSI  # Send '1' bit
        ELSE:
            io_state = io_state & ~BIT_SPI_MOSI # Send '0' bit
        OUTPUT(IO_PORT, io_state)

        io_state = io_state | BIT_SPI_CLK  # Set SPI_CLK HIGH (Clock Data)
        OUTPUT(IO_PORT, io_state)

    io_state = io_state & ~BIT_SPI_CLK  # Finish last bit transfer
    OUTPUT(IO_PORT, io_state)

# ---------------------- INTERRUPT HANDLER (CTC-BASED TIMING) ---------------------- #
FUNCTION ISR_CTC():
    io_state = io_state | BIT_CTC_ON   # Set pulse ON time
    OUTPUT(IO_PORT, io_state)

    WAIT_FOR_TIMER(pulse_width)        # Wait for ON duration

    io_state = io_state & ~BIT_CTC_ON  # Turn pulse OFF
    OUTPUT(IO_PORT, io_state)

    WAIT_FOR_TIMER(pulse_frequency - pulse_width)  # Wait for next cycle

# ---------------------- SYSTEM STARTUP ---------------------- #
INITIALIZE()
MAIN_LOOP()

```



# MATLAB file 
comprehensive  that includes both the simulator class and test functionality.

To use this simulator:

1. Save the entire code as `TECAPG.m`
2. In MATLAB command window, run:
```matlab
apg = TECAPG();
```

Features:
1. All-in-one file with complete functionality
2. Interactive GUI with:
   - Pulse parameter controls
   - Real-time waveform display
   - Status monitoring
   - Fault handling

3. Simulated behavior:
   - Temperature changes
   - Voltage drops/recovery
   - Waveform with noise and ringing
   - Safety limit enforcement


```
% Save this as TECAPG.m
classdef TECAPG < handle
    properties (Constant)
        % System Constants
        MAX_TEMP_C = 70
        MAX_VOLTAGE = 200
        MIN_PULSE_WIDTH_NS = 50
        MAX_PULSE_WIDTH_NS = 1000
        MIN_FREQ_HZ = 10
        MAX_FREQ_HZ = 10000
        MAX_DUTY_CYCLE = 0.1
    end
    
    properties
        % System State
        systemState = 'IDLE'
        faultState = false
        lastFault = ''
        pulseCount = 0
        simMode = true
        
        % Parameters
        pulseWidth = 100  % ns
        frequency = 1000  % Hz
        
        % Simulated Values
        simTemp = 25
        simVoltage = 150
        
        % GUI Elements
        mainFig
        tempText
        voltText
        stateText
        waveAxes
        pulseText
        updateTimer
    end
    
    methods
        function obj = TECAPG()
            % Create and setup GUI
            createGUI(obj);
            startTimer(obj);
        end
        
        function createGUI(obj)
            % Main window
            obj.mainFig = figure('Name', 'TEC-APG Controller', ...
                'Position', [100 100 900 600], ...
                'NumberTitle', 'off', ...
                'MenuBar', 'none', ...
                'Color', [0.9 0.9 0.9]);
            
            % Create panels
            controlPanel = uipanel('Parent', obj.mainFig, ...
                'Title', 'Controls', ...
                'Position', [0.02 0.7 0.96 0.28]);
            
            wavePanel = uipanel('Parent', obj.mainFig, ...
                'Title', 'Waveform Display', ...
                'Position', [0.02 0.02 0.96 0.66]);
            
            % Control elements
            % Pulse width control
            uicontrol('Parent', controlPanel, ...
                'Style', 'text', ...
                'String', 'Pulse Width (ns):', ...
                'Position', [10 120 100 20]);
            
            uicontrol('Parent', controlPanel, ...
                'Style', 'edit', ...
                'String', num2str(obj.pulseWidth), ...
                'Position', [120 120 60 20], ...
                'Callback', @(s,~)obj.setPulseWidth(str2double(get(s,'String'))));
            
            % Frequency control
            uicontrol('Parent', controlPanel, ...
                'Style', 'text', ...
                'String', 'Frequency (Hz):', ...
                'Position', [10 90 100 20]);
            
            uicontrol('Parent', controlPanel, ...
                'Style', 'edit', ...
                'String', num2str(obj.frequency), ...
                'Position', [120 90 60 20], ...
                'Callback', @(s,~)obj.setFrequency(str2double(get(s,'String'))));
            
            % Trigger button
            uicontrol('Parent', controlPanel, ...
                'Style', 'pushbutton', ...
                'String', 'TRIGGER', ...
                'Position', [10 20 80 50], ...
                'BackgroundColor', [0.8 0.2 0.2], ...
                'ForegroundColor', 'white', ...
                'Callback', @(~,~)obj.triggerPulse());
            
            % Clear fault button
            uicontrol('Parent', controlPanel, ...
                'Style', 'pushbutton', ...
                'String', 'Clear Fault', ...
                'Position', [100 20 80 50], ...
                'Callback', @(~,~)obj.clearFault());
            
            % Status displays
            obj.stateText = uicontrol('Parent', controlPanel, ...
                'Style', 'text', ...
                'String', 'State: IDLE', ...
                'Position', [200 120 200 20], ...
                'HorizontalAlignment', 'left');
            
            obj.tempText = uicontrol('Parent', controlPanel, ...
                'Style', 'text', ...
                'String', sprintf('Temp: %.1f°C', obj.simTemp), ...
                'Position', [200 90 200 20], ...
                'HorizontalAlignment', 'left');
            
            obj.voltText = uicontrol('Parent', controlPanel, ...
                'Style', 'text', ...
                'String', sprintf('Voltage: %.1fV', obj.simVoltage), ...
                'Position', [200 60 200 20], ...
                'HorizontalAlignment', 'left');
            
            obj.pulseText = uicontrol('Parent', controlPanel, ...
                'Style', 'text', ...
                'String', sprintf('Pulses: %d', obj.pulseCount), ...
                'Position', [200 30 200 20], ...
                'HorizontalAlignment', 'left');
            
            % Waveform display
            obj.waveAxes = axes('Parent', wavePanel, ...
                'Position', [0.1 0.1 0.85 0.85]);
            xlabel(obj.waveAxes, 'Time (ns)');
            ylabel(obj.waveAxes, 'Voltage (V)');
            title(obj.waveAxes, 'Pulse Waveform');
            grid(obj.waveAxes, 'on');
            
            % Generate initial waveform
            obj.updateWaveform();
        end
        
        function startTimer(obj)
            % Create and start update timer
            obj.updateTimer = timer('ExecutionMode', 'fixedRate', ...
                'Period', 0.1, ... % Update every 100ms
                'TimerFcn', @(~,~)obj.updateSimulation());
            start(obj.updateTimer);
        end
        
        function setPulseWidth(obj, width)
            if width >= obj.MIN_PULSE_WIDTH_NS && width <= obj.MAX_PULSE_WIDTH_NS
                obj.pulseWidth = width;
                obj.updateWaveform();
            else
                errordlg(sprintf('Pulse width must be between %d and %d ns', ...
                    obj.MIN_PULSE_WIDTH_NS, obj.MAX_PULSE_WIDTH_NS), ...
                    'Invalid Parameter');
            end
        end
        
        function setFrequency(obj, freq)
            if freq >= obj.MIN_FREQ_HZ && freq <= obj.MAX_FREQ_HZ
                obj.frequency = freq;
                obj.updateWaveform();
            else
                errordlg(sprintf('Frequency must be between %d and %d Hz', ...
                    obj.MIN_FREQ_HZ, obj.MAX_FREQ_HZ), ...
                    'Invalid Parameter');
            end
        end
        
        function triggerPulse(obj)
            if ~obj.checkSafety()
                return;
            end
            
            % Generate pulse
            obj.pulseCount = obj.pulseCount + 1;
            obj.simTemp = obj.simTemp + 0.5;
            obj.simVoltage = max(100, obj.simVoltage - 2);
            
            % Update displays
            obj.updateWaveform();
            obj.updateDisplays();
        end
        
        function safe = checkSafety(obj)
            safe = true;
            
            % Check temperature
            if obj.simTemp > obj.MAX_TEMP_C
                safe = false;
                obj.setFault('OVER_TEMPERATURE');
            end
            
            % Check voltage
            if obj.simVoltage > obj.MAX_VOLTAGE
                safe = false;
                obj.setFault('OVER_VOLTAGE');
            end
            
            % Check duty cycle
            dutyCycle = (obj.pulseWidth * obj.frequency) / 1e9;
            if dutyCycle > obj.MAX_DUTY_CYCLE
                safe = false;
                obj.setFault('EXCESSIVE_DUTY_CYCLE');
            end
        end
        
        function setFault(obj, fault)
            obj.faultState = true;
            obj.lastFault = fault;
            obj.systemState = 'FAULT';
            obj.updateDisplays();
        end
        
        function clearFault(obj)
            if obj.checkSafety()
                obj.faultState = false;
                obj.lastFault = '';
                obj.systemState = 'IDLE';
                obj.updateDisplays();
            end
        end
        
        function updateWaveform(obj)
            % Generate time base
            t = linspace(0, 1000, 1000);
            
            % Create base pulse
            pulse = zeros(size(t));
            pulseStart = 100;
            pulseEnd = pulseStart + obj.pulseWidth;
            pulse(t >= pulseStart & t < pulseEnd) = obj.simVoltage;
            
            % Add noise and ringing
            noise = randn(size(t)) * 2;
            ringing = exp(-(t-pulseEnd)/20) .* sin(2*pi*0.1*t) * 10;
            ringing(t < pulseEnd) = 0;
            
            % Combine waveform components
            waveform = pulse + noise + ringing;
            
            % Update plot
            plot(obj.waveAxes, t, waveform, 'b-');
            grid(obj.waveAxes, 'on');
            xlim(obj.waveAxes, [0 1000]);
            ylim(obj.waveAxes, [-20 obj.MAX_VOLTAGE*1.1]);
        end
        
        function updateDisplays(obj)
            % Update all status displays
            if obj.faultState
                stateStr = sprintf('State: FAULT (%s)', obj.lastFault);
                set(obj.stateText, 'ForegroundColor', 'red');
            else
                stateStr = sprintf('State: %s', obj.systemState);
                set(obj.stateText, 'ForegroundColor', 'black');
            end
            
            set(obj.stateText, 'String', stateStr);
            set(obj.tempText, 'String', sprintf('Temp: %.1f°C', obj.simTemp));
            set(obj.voltText, 'String', sprintf('Voltage: %.1fV', obj.simVoltage));
            set(obj.pulseText, 'String', sprintf('Pulses: %d', obj.pulseCount));
        end
        
        function updateSimulation(obj)
            % Simulate cooling
            if obj.simTemp > 25
                obj.simTemp = obj.simTemp - 0.1;
            end
            
            % Simulate voltage recovery
            if obj.simVoltage < 150
                obj.simVoltage = obj.simVoltage + 0.5;
            end
            
            obj.updateDisplays();
        end
        
        function delete(obj)
            % Cleanup on object deletion
            if isvalid(obj.updateTimer)
                stop(obj.updateTimer);
                delete(obj.updateTimer);
            end
            if isvalid(obj.mainFig)
                delete(obj.mainFig);
            end
        end
    end
end

% To run the simulator, execute this in MATLAB command window:
% >> apg = TECAPG();
```

```
>> TECAPG
Warning: MATLAB has disabled some advanced graphics rendering features by switching to software OpenGL. For more information, click here. 

ans = 

  TECAPG with properties:

            MAX_TEMP_C: 70
           MAX_VOLTAGE: 200
    MIN_PULSE_WIDTH_NS: 50
    MAX_PULSE_WIDTH_NS: 1000
           MIN_FREQ_HZ: 10
           MAX_FREQ_HZ: 10000
        MAX_DUTY_CYCLE: 0.1000
           systemState: 'IDLE'
            faultState: 0
             lastFault: ''
            pulseCount: 0
               simMode: 1
            pulseWidth: 100
             frequency: 1000
               simTemp: 25
            simVoltage: 150
               mainFig: [1×1 Figure]
              tempText: [1×1 UIControl]
              voltText: [1×1 UIControl]
             stateText: [1×1 UIControl]
              waveAxes: [1×1 Axes]
             pulseText: [1×1 UIControl]
           updateTimer: [1×1 timer]

>> 
```

![image](https://github.com/user-attachments/assets/0db6fa3f-e62f-4343-aad6-eeb35ec6c2d4)



# ref
- https://hackaday.com/2013/08/06/avalanche-pulse-generator-design/
- https://www.codrey.com/electronic-circuits/avalanche-pulse-generator-an-introduction/
- https://en.wikipedia.org/wiki/Avalanche_transistor
- https://dodgyengineering.com/2016/08/10/junk-box-2n3904-avalanche-pulse-generator/
- 
