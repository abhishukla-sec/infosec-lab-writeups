OverTheWire: Bandit — Lab Write-Ups

Platform: OverTheWire Wargames
Category: Linux Fundamentals & Command Line
Environment: Kali Linux VM
OpSec Note: All level passwords/flags are intentionally `[REDACTED]` in accordance with community guidelines and operational security best practices.


-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Level 0 → Level 1
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
1. Objective
> Connect to the OverTheWire Bandit server via SSH and read the password stored in the `readme` file inside the home directory.

2. Enumeration (What I Checked)
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls -la```

3.Solution
```bash
cat readme
```
Output: [REDACTED]

4. Key Takeaway
Concept Learned: Remote servers are accessed securely over non-standard ports using the -p flag in ssh, and cat outputs file contents directly to the terminal.

## Level 1 → Level 2

1. Objective
Read the password stored in a file named - (dashed filename) inside the home directory.

2. Enumeration (What I Checked)
```bash
ls -la
```
Observation: A file named - exists, but running cat - hangs because Linux interprets a standalone - as standard input (stdin).

3. Solution
```bash
cat ./-
```
Output: [REDACTED]

4. Key Takeaway
Concept Learned: Prefixing special filenames with ./ forces the shell to treat the name as a relative file path rather than a command-line option or stdin.
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Level 2 → Level 3
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

1. Objective
Read the password stored in a file containing spaces and leading dashes in its name (--spaces in this filename--).

2. Enumeration (What I Checked)
```bash
ls -la
```
observation: Running cat without quotes splits words at every space, while leading -- characters are interpreted as command-line options.

3. Solution
```bash
cat ./"--spaces in this filename--"
```
Output: [REDACTED]

4. Key Takeaway
Concept Learned: Combining ./ with double quotes (" ") prevents the shell from splitting spaces and stops cat from treating leading dashes (--) as flags.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Level 3 → Level 4
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

1. Objective
Find and read the password hidden inside the inhere directory.
2. Enumeration (What I Checked)
```bash
cd inhere
ls
ls -la```
Observation: Standard ls showed an empty directory, while ls -la revealed a hidden file starting with a dot (...Hiding-From-You).

3. Solution
```bash
cat ./...Hiding-From-You
```
Output: [REDACTED]

4. Key Takeaway
Concept Learned: In Linux, any file or directory starting with a period (.) is hidden by default and requires the -a flag with ls to view.
OverTheWire: Bandit Wargame Walkthrough (Levels 4 → 11)

A structured documentation of my hands-on Linux command-line and cybersecurity fundamentals practice on OverTheWire Bandit.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Level 4 → Level 5
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------


@objective

Find the password for the next level stored in the only human-readable file inside the inhere directory.

@observation

• Navigating into inhere revealed 10 files named -file00 through -file09.
• Running cat -file00 threw an invalid option error (-f) because the shell treats anything starting with a hyphen (-) as a command flag rather than a filename.
• Most files contained raw binary/non-readable data, which can mess up the terminal display if printed directly.

@solution

```bash
cd inhere
file ./*
cat ./-file07
```
Output: <REDACTED_PASSWORD>
 

@learned

• Handling Dashed Filenames: Prefixing a filename with ./ (current directory) or using -- (end of command options) tells Linux to treat -file00 strictly as a file path/argument, not a flag.
• File Type Identification: The file command inspects file headers/magic bytes to distinguish ASCII text (human-readable) from binary data without needing to open every file manually.
• Terminal Recovery: Learned that the reset command restores a terminal if binary output corrupts the screen characters.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Level 5 → Level 6
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------


@objective

Locate the password file somewhere under the inhere directory that meets three specific criteria:
1. Human-readable
2. Exactly 1033 bytes in size
3. Not executable

@observation

• The inhere directory contained 20 subdirectories (maybehere00 through maybehere19), each holding multiple hidden and regular files. Checking them manually was impossible.

@solution

```bash
cd inhere
find . -type f -readable ! -executable -size 1033c
cat ./maybehere07/.file2
```
Output: <REDACTED_PASSWORD>

@learned

• Deep Directory Searching (find): Used find to recursively scan nested subdirectories based on file metadata rather than reading file contents.
• Precision Filtering: Combined multiple flags in a single query: -type f (regular files only), -size 1033c (c stands for exact bytes), -readable, and ! -executable (! negates the condition).

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Level 6 → Level 7
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------


@objective

Find the password stored somewhere on the entire server with the following properties:
1. Owned by user bandit7
2. Owned by group bandit6
3. Exactly 33 bytes in size

@observation

• Unlike previous levels, there was no inhere folder in the home directory; the file could be anywhere starting from the root (/) filesystem.
• Scanning from / generated thousands of Permission denied errors across restricted system directories, hiding the actual result.

@solution

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```
Output: <REDACTED_PASSWORD>
 
(Located inside /var/lib/dpkg/info/, a system directory containing thousands of package metadata files).

@learned

• Ownership & Metadata Search: Used -user and -group flags with find to locate files based on Linux user/group permissions.
• Error Redirection (2>/dev/null): Understood standard streams—2> redirects stderr (error messages) into /dev/null (Linux's black hole), leaving only clean valid matches on the screen.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Level 7 → Level 8
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------


@objective

Retrieve the password stored inside data.txt right next to the word millionth.

@observation

• data.txt was a massive dictionary-style text file with tens of thousands of lines, making manual scrolling impractical.
• Checked the level's recommended toolkit (man, grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd) to pick the right text-filtering tool.

@solution

```bash
grep "millionth" data.txt
```
Output: millionth <REDACTED_PASSWORD>


@learned

• Pattern Matching (grep): Learned how grep searches large files line-by-line and prints only the exact line matching a specific keyword.
• Manual Pages (man): Used man <command> to read built-in documentation and explore flags for unfamiliar Linux utilities.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Level 8 → Level 9
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------


@objective

Find the password stored in data.txt, which is the only line of text that occurs just once.

@observation

• data.txt contained thousands of repeated 32-character strings shuffled in random order.
• Running uniq directly failed to filter duplicates because uniq only detects adjacent matching lines.

@solution

```bash
sort data.txt | uniq -u
```
Output: <REDACTED_PASSWORD>


@learned

• Command Chaining with Pipes (|): Connected the standard output (stdout) of sort directly into the standard input (stdin) of uniq without creating temporary files.
• Sorting & Deduplication: sort groups identical lines together alphabetically, allowing uniq -u to isolate the single unique line (-u = unique only).

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Level 9 → Level 10
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------


@objective

Extract the password stored in data.txt inside one of the few human-readable strings, preceded by several = characters.

@observation

• Running cat data.txt dumped unreadable binary garbage because data.txt was a binary data file containing embedded text strings.

@solution

```bash
strings data.txt | grep "="
```
Output: ========== the password is <REDACTED_PASSWORD>


@learned

• Binary Text Extraction (strings): Learned that strings scans binary/non-text files and extracts sequences of printable ASCII characters, which can then be piped into grep for targeted filtering.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Level 10 -> Level 11
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

@objective

Decode the password stored in data.txt, which contains Base64 encoded data.

@observation

• Reading data.txt showed a text string ending with == (VGhlIHBhc3N3b3JkIGlz...), a classic signature of Base64 encoding.

@solution

```bash
base64 -d data.txt
```
Output: The password is <REDACTED_PASSWORD>
 

@learned

• Encoding vs. Encryption: Understood that Base64 is an encoding scheme (used to safely transmit binary data as ASCII text), not encryption, and can be reversed directly using base64 -d (--decode).

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Level 11 → Level 12
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------


@objective

Decrypt the password stored in data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions (ROT13).

@observation

• cat data.txt printed Gur cnffjbeq vf..., where numbers and spaces were untouched, but English letters were shifted by 13 places (a Caesar cipher variant).

@solution

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
Output: The password is <REDACTED_PASSWORD>
```
 
@learned
• Character Translation (tr): Used tr via a pipe to map the first half of the alphabet (A-M, a-m) to the second half (N-Z, n-z) and vice versa.
• Symmetric Ciphers: Since the English alphabet has 26 letters, shifting by 13 twice returns the original text—so the same command both encodes and decodes ROT13.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## level 12 -> level 13 
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

The Mission: Navigate a read-only environment to decode a hex-encoded payload (data.txt) buried beneath multiple alternating layers of compression (gzip, bzip2, and tar) to retrieve the credentials for Level 13.

@Technical Arsenal & Skills


@Skill Domain--Tools Used	Practical Application

Environment Hygiene
	mkdir, cp, rm	Isolating payloads inside /tmp to bypass read-only directory limits
Binary Forensics
	xxd, file	Reversing ASCII hexdumps and inspecting magic bytes instead of trusting file names
Archive Extraction
	gzip, bzip2, tar	Unpacking nested, multi-format compression layers systematically

 Technical Arsenal & SkillsExport to Sheets

 Step-by-Step Execution


🔹 Phase 1: Workspace Isolation

Since the home directory restricts write permissions, I spun up an isolated sandbox inside /tmp to safely manipulate the payload without cluttering shared system folders.
```bash
mkdir -p /tmp/alexis
cp ~/data.txt /tmp/alexis
cd /tmp/alexis
```
 
🔹 Phase 2: Hexdump Reversal

Viewing data.txt revealed a formatted hexdump rather than readable text. I converted the hex back into its raw binary state using xxd:
bash
xxd -r data.txt > raw_payload
 

🔹 Phase 3: Peeling Back the Compression Layers

Using file to inspect the underlying magic bytes, I discovered the binary was wrapped in a recurring loop of gzip, bzip2, and tar archives. I unpacked each layer iteratively:
bash
 1️⃣ Identify the true file signature
file raw_payload

 2️⃣ Decompress Gzip (explicit .gz extension required)
mv raw_payload payload.gz && gzip -d payload.gz

 3️⃣ Decompress Bzip2
bzip2 -d payload

 4️⃣ Extract Tar archive
tar -xf payload.out

Pro Tip: Linux decompression utilities behave differently—gzip enforces strict file extensions (.gz), whereas tar reads file headers directly. Checking file after every single step prevented syntax roadblocks.

🔹 Phase 4: Flag Retrieval & Cleanup

Once the final layer resolved into plain ASCII text, I extracted the key and wiped my temporary workspace to maintain clean system hygiene:
bash
cat data_final.txt
rm -rf /tmp/lvl12_workspace


@Engineering Takeaways for Real-World Security

• Header Verification Over Extensions: Malware and obfuscated payloads frequently mask or strip file extensions; relying on magic bytes (file) is essential in incident response.
• Automation Mindset: Manually unwrapping nested layers demonstrates why Bash scripting (while loops) is critical for scaling repetitive forensic tasks.
