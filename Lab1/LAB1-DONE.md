# Lab 1 — Execution checklist

## Done on your machine (local Git)

- [x] `Lab1` Eclipse project files (`.project`, `.classpath`, `src/HelloWorld.java`)
- [x] First commit on `master`
- [x] Branch `conflict-demo` with different message
- [x] Conflicting commit on `master` (same line)
- [x] Merge conflict created
- [x] Conflict resolved (markers removed)
- [x] Merge commit on `master`

Verify anytime:

```bash
cd "c:\Users\hamza\OneDrive\Documents\Desktop\school\summer 2026\SEG2105\Lab1"
git log --oneline --graph --all
```

## YOU must do today (≈15 min)

### A. Install Eclipse

1. https://www.eclipse.org/downloads/
2. **Eclipse IDE for Java Developers**
3. **File → Import → General → Existing Projects into Workspace**
4. Select folder: `...\SEG2105\Lab1`
5. Run: right-click `HelloWorld.java` → **Run As → Java Application**

### B. Push to GitHub

1. Create repo on GitHub (empty, no README): e.g. `SEG2105` or `seg2105-lab1`
2. In terminal:

```bash
cd "c:\Users\hamza\OneDrive\Documents\Desktop\school\summer 2026\SEG2105\Lab1"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin master
git push origin conflict-demo
```

3. In Eclipse (optional): **Team → Push** after importing the same folder.

### C. TA demo one-liner

> "I branched to `conflict-demo`, changed the same line on both branches, merged into master, resolved the `<<<<<<<` markers manually, and pushed both branches."
