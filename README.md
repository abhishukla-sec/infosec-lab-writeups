OverTheWire: Bandit — Lab Write-Ups

Platform: OverTheWire Wargames
Category: Linux Fundamentals & Command Line
Environment: Kali Linux VM
OpSec Note: All level passwords/flags are intentionally `[REDACTED]` in accordance with community guidelines and operational security best practices.

---

Level 0 → Level 1

1. Objective
> Connect to the OverTheWire Bandit server via SSH and read the password stored in the `readme` file inside the home directory.

2. Enumeration (What I Checked)
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls -la'''

3.Solution
'''bash
cat readme '''
Output: [REDACTED]

4. Key Takeaway
Concept Learned: Remote servers are accessed securely over non-standard ports using the -p flag in ssh, and cat outputs file contents directly to the terminal.

Level 1 → Level 2

1. Objective
Read the password stored in a file named - (dashed filename) inside the home directory.

2. Enumeration (What I Checked)
'''bash
ls -la
'''
Observation: A file named - exists, but running cat - hangs because Linux interprets a standalone - as standard input (stdin).

3. Solution
'''bash
cat ./-'''
Output: [REDACTED]

4. Key Takeaway
Concept Learned: Prefixing special filenames with ./ forces the shell to treat the name as a relative file path rather than a command-line option or stdin.
Level 2 → Level 3

1. Objective
Read the password stored in a file containing spaces and leading dashes in its name (--spaces in this filename--).

2. Enumeration (What I Checked)
'''bash
ls -la'''
observation: Running cat without quotes splits words at every space, while leading -- characters are interpreted as command-line options.

3. Solution
'''bash
cat ./"--spaces in this filename--"
'''
Output: [REDACTED]

4. Key Takeaway
Concept Learned: Combining ./ with double quotes (" ") prevents the shell from splitting spaces and stops cat from treating leading dashes (--) as flags.

Level 3 → Level 4

1. Objective
Find and read the password hidden inside the inhere directory.
2. Enumeration (What I Checked)
'''bash
cd inhere
ls
ls -la'''
Observation: Standard ls showed an empty directory, while ls -la revealed a hidden file starting with a dot (...Hiding-From-You).

3. Solution
'''bash
cat ./...Hiding-From-You'''
Output: [REDACTED]

4. Key Takeaway
Concept Learned: In Linux, any file or directory starting with a period (.) is hidden by default and requires the -a flag with ls to view.
