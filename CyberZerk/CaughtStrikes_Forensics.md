


# Caught Strikes — USB Keyboard Forensics

**Category:** Digital Forensics  
**Difficulty:** Average  

## 1. Challenge Description

The challenge provides two files:

- `strikes.pcap`: A packet capture containing USB communication between a keyboard and a computer.
- `README.txt`: Additional challenge information.

![alt text](images/image.png)
The objective is to analyze the USB traffic, reconstruct the keystrokes recorded in the capture, and recover the text typed using the keyboard.

## 2. Initial Investigation

The first step was to inspect the PCAP file using Wireshark or `tshark`.

Since the capture contains USB traffic, the objective is to identify USB HID (Human Interface Device) reports.

USB keyboards communicate with the host by sending HID reports containing information about pressed keys, modifier keys (such as Shift and Ctrl), and key-release events.

We used `tshark` to extract the USB keyboard data directly from the capture.

```bash
tshark -r strikes.pcap -Y 'usb.capdata' -T fields -e usb.capdata
```
![alt text](images/image-1.png)

**Explanation of the command:**

- `-r strikes.pcap`: Reads the packet capture file.
- `-Y 'usb.capdata'`: Filters packets containing USB captured data.
- `-T fields`: Displays selected fields instead of the complete packet information.
- `-e usb.capdata`: Extracts the USB payload.

The output consists of hexadecimal values representing USB HID reports.

For example:

```text
0000000000000000
0002000000000000
0000000000000000
0005000000000000
```

These hexadecimal sequences are not the actual characters typed. They represent keyboard events that must be decoded.

## 3. Understanding USB HID Reports

A standard USB HID keyboard report is generally 8 bytes long.

Its structure is:

| Byte | Description |
|---|---|
| Byte 0 | Modifier keys (Shift, Ctrl, Alt, etc.) |
| Byte 1 | Reserved byte |
| Byte 2 | First pressed key |
| Bytes 3–7 | Additional pressed keys |

Each key is represented by a numerical HID usage code.

For example:

| HID Code | Character |
|---|---|
| `0x04` | a |
| `0x05` | b |
| `0x06` | c |
| `0x08` | e |
| `0x0A` | g |
| `0x1D` | z |
| `0x1E` | 1 |
| `0x27` | 0 |
| `0x28` | Enter |
| `0x2C` | Space |

The first byte also contains modifier information. In particular, the Shift key changes how a keycode should be interpreted.

Another important detail is that keyboards send reports when keys are released. These reports generally contain zero in the keycode position. They must be ignored when reconstructing the typed text.

Therefore, we need a script that:
1. Extracts the USB reports.
2. Converts hexadecimal data into bytes.
3. Reads the modifier byte and keycode.
4. Ignores key-release reports.
5. Translates the keycodes into characters.
6. Reconstructs the original text.

## 4. Developing the Python Decoder

Instead of manually translating every hexadecimal value, we created a Python script named `decode.py` to automate the reconstruction of the keystrokes.

The script uses the `subprocess` module to execute `tshark`, extract USB HID reports from the PCAP file, and decode the captured keycodes using a predefined keyboard mapping.

### 4.1. Creating and implementing the script

We created the Python file using Nano:

```bash
nano decode.py
```

The following is the complete script:

```python
import subprocess

keymap = {
    0x04:'a', 0x05:'b', 0x06:'c', 0x07:'d',
    0x08:'e', 0x09:'f', 0x0a:'g', 0x0b:'h',
    0x0c:'i', 0x0d:'j', 0x0e:'k', 0x0f:'l',
    0x10:'m', 0x11:'n', 0x12:'o', 0x13:'p',
    0x14:'q', 0x15:'r', 0x16:'s', 0x17:'t',
    0x18:'u', 0x19:'v', 0x1a:'w', 0x1b:'x',
    0x1c:'y', 0x1d:'z',

    0x1e:'1', 0x1f:'2', 0x20:'3', 0x21:'4',
    0x22:'5', 0x23:'6', 0x24:'7', 0x25:'8',
    0x26:'9', 0x27:'0',

    0x28:'\n',
    0x2c:' ',
    0x2d:'-',
    0x2e:'=',
    0x2f:'[',
    0x30:']',
    0x31:'\\',
    0x33:';',
    0x34:"'",
    0x35:'`',
    0x36:',',
    0x37:'.',
    0x38:'/',
}

cmd = [
    "tshark", "-r", "frappes.pcap",
    "-Y", "usb.capdata",
    "-T", "fields",
    "-e", "usb.capdata"
]

reports = subprocess.check_output(cmd, text=True).splitlines()

result = ""

for report in reports:
    report = report.replace(":", "").strip()

    if len(report) < 16:
        continue

    data = bytes.fromhex(report)

    modifier = data[0]
    keycode = data[2]

    # Ignore key-release packets
    if keycode == 0:
        continue

    if keycode not in keymap:
        result += f"[0x{keycode:02x}]"
        continue

    char = keymap[keycode]

    # Shift
    if modifier & 0x22:
        if char.isalpha():
            char = char.upper()
        elif char == '1': char = '!'
        elif char == '2': char = '@'
        elif char == '3': char = '#'
        elif char == '4': char = '$'
        elif char == '5': char = '%'
        elif char == '6': char = '^'
        elif char == '7': char = '&'
        elif char == '8': char = '*'
        elif char == '9': char = '('
        elif char == '0': char = ')'
        elif char == '-': char = '_'
        elif char == '=': char = '+'
        elif char == '[': char = '{'
        elif char == ']': char = '}'

    result += char

print(result)
```

### 4.2. How the script works

The script automates the entire decoding process. First, it defines a dictionary called `keymap` that associates USB HID keycodes with their corresponding characters, including letters, numbers, and common symbols. It then uses the `subprocess` module to execute `tshark` and extract the `usb.capdata` field from the PCAP file. The extracted hexadecimal reports are stored in a list and processed one by one.

For each report, the script removes unnecessary separators and converts the hexadecimal data into bytes using `bytes.fromhex()`. It then reads the modifier byte (`data[0]`) and the first keycode (`data[2]`). Reports containing a zero keycode are ignored because they represent key-release events rather than new keystrokes. If a keycode exists in the predefined mapping, it is translated into its corresponding character. Otherwise, the script displays the unknown keycode in hexadecimal format. The script also checks the modifier byte using the bitmask `0x22` to detect whether either Shift key was pressed. When Shift is active, it converts letters to uppercase and replaces numbers and symbols with their shifted equivalents. Finally, each decoded character is appended to the `result` string, which is printed at the end to reconstruct the text typed on the keyboard.


## 5. Running the Decoder

After saving the script, we executed it using Python 3:

```bash
python3 decode.py
```

The script automatically extracted and decoded the USB HID reports.

Instead of manually analyzing hundreds of hexadecimal values, we obtained the reconstructed keyboard input directly.

![alt text](images/image-2.png)

## 6. Recovering the Flag

The output revealed the text typed on the keyboard (the flag):

```text
CyberZerk{usb_h1d_k3yb0ard_r3p0rt_8_0ct3ts}
```

<badge color="success">Challenge solved</badge>



## 7. Conclusion

This challenge demonstrated how USB keyboard traffic can be analyzed during a digital forensic investigation.

Although the PCAP file contained hexadecimal data rather than readable text, understanding the USB HID report structure allowed us to reconstruct the original keystrokes.

By extracting USB payloads with `tshark` and developing a Python decoder, we successfully translated the captured keycodes into readable characters and recovered the flag.

The main lesson is that USB HID traffic can reveal sensitive information typed through a keyboard if an attacker or investigator obtains access to an appropriate packet capture.
