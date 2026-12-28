# Domain 3 Baseline Assessment Results

- **Challenge:** Challenge 81 — Snapdragon AI Lab Build & Present Challenge 2026
- **Organizer:** Qualcomm
- **Domain:** Domain 3 — Emerging Technologies
- **Student:** Bhakeyalakshmi D (`7376251CS134`)
- **Department / Year:** B.E. CSE / II Year (Batch 2025–2029)
- **Baseline Areas:** Computer hardware basics, operating system & file management, command-line basics, digital safety
- **Assessment Method:** 4-question beginner baseline submitted as a consolidated set of answers (reviewed and formatted with AI assistance)
- **Recorded Score:** **4 / 4**

---

## Questions and Submitted Answers

### D3-Q1 (Hardware Basics)
- **Question:** What is the difference between RAM and SSD/HDD storage?
- **Submitted Answer:**
  - **RAM (Random Access Memory):** Volatile, fast temporary memory holding data/programs currently in use. Data is lost when power is turned off.
  - **SSD/HDD Storage:** Non-volatile, permanent storage that retains data even when powered off. Slower than RAM but much larger capacity.
  - **Key difference:** RAM is temporary and fast; SSD/HDD is permanent and slower.
- **Result:** Correct (1/1)

### D3-Q2 (OS & File Management)
- **Question:** Name two functions of an Operating System.
- **Submitted Answer:**
  1. **Process/memory management** — manages running programs, CPU scheduling, and RAM allocation.
  2. **File system management** — organizes, stores, and retrieves files and folders on storage devices.
- **Result:** Correct (1/1)

### D3-Q3 (Command-Line Basics)
- **Question:** What does the `cd` command do?
- **Submitted Answer:** `cd` stands for "change directory". It changes the current working directory in the terminal/PowerShell (e.g., `cd Documents` moves into `Documents`; `cd ..` moves up one level).
- **Result:** Correct (1/1)

### D3-Q4 (Digital Safety)
- **Question:** Why should you never push passwords, API keys, or GitHub tokens to a public repository?
- **Submitted Answer:**
  - Anyone on the internet (including automated bots) can see public repos.
  - Leaked keys can be abused immediately to access services, incur charges, steal data, or compromise accounts.
  - Git history keeps deleted secrets unless properly purged, so they can still be recovered.
  - Best practice: store secrets in environment variables or secret managers and exclude secret files via `.gitignore`. Revoke/rotate any leaked key immediately.
- **Result:** Correct (1/1)

---

## Baseline Summary & Areas to Improve
- **Strengths:** Understanding RAM vs storage, core OS functions, basic `cd` navigation, and repository secret safety.
- **Areas to practice next:** Basic networking concepts (IP, DNS, ports, HTTP/HTTPS) for Week 2, and small automation/log-parsing scripts for Week 3.
