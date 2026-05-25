# SEG2105 — Do today (execution order)

## Status right now

| Task | Status |
|------|--------|
| Folder structure (`Lab1`, `Lab2`, `Assignments`, `Project`) | Done |
| Lab1 Java + Eclipse project files | Done |
| Lab1 Git: branches + merge conflict + resolution | Done locally |
| `git push` to GitHub | **You** — need repo URL |
| Install Eclipse | **You** — not on PC yet |
| Install Android Studio + API 33 | **You** — not on PC yet |

---

## Step 1 — Finish Lab 1 push (15 min)

```powershell
cd "c:\Users\hamza\OneDrive\Documents\Desktop\school\summer 2026\SEG2105\Lab1"
git log --oneline --graph --all
```

Create GitHub repo → then:

```powershell
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin master
git push origin conflict-demo
```

Import `Lab1` folder into Eclipse and run `HelloWorld` once for the demo.

---

## Step 2 — Install Android Studio (tonight, ~1 hour)

```powershell
winget install Google.AndroidStudio --accept-package-agreements --accept-source-agreements
```

After install: **SDK Manager** → install **API 33** → **Device Manager** → create emulator → empty app → **Run**.

---

## Step 3 — Install Eclipse (Lab 1 demo)

Download: https://www.eclipse.org/downloads/ → **Java Developers** → Import existing `Lab1` project.

---

## Java note on your PC

You have **JDK 17** (Adoptium) and old **Java 8** on PATH. For Eclipse, use JDK 17 in **Window → Preferences → Java → Installed JREs**.

Run from Lab1 folder:

```powershell
javac -d bin src\HelloWorld.java
java -cp bin HelloWorld
```

(Use full JDK 17 `java` if you get version errors.)
