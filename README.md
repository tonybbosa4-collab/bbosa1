# bbossa1
# Bbosa1

> A versatile Python utility module for file operations, networking, Android/Termux support, media downloads, and more — built to make Python code shorter, cleaner, and easier.

**Developer:** Tony Bbosa
**Aim:** Make Python code easy and dramatically reduce the number of lines you need to write.
**under company**:UNION OF SECRET MINDS

---

## ✨ Features at a Glance

| Category | What You Get |
|---|---|
| 🎨 **Colors & Output** | Red/green/blue text, rainbow words, backgrounds, banners, typewriter effect |
| 📁 **Files & Directories** | Read, write, append, copy, delete, size (human-readable), list, make dirs |
| 📊 **JSON** | One-line `save_json` / `load_json` for config & data |
| 🔐 **Hashing & Encoding** | MD5, SHA-256, Base64 encode/decode, file hashing |
| 🕒 **Time** | Current time, timestamps, stopwatch benchmark, sleep |
| 💻 **System & Android** | Run commands, system info, beep, clear screen, Termux toast, Android properties |
| 🌐 **Network** | IP lookup, local IP, ping, port check, port scanner |
| 🕸 **Web & Media** | Fetch HTML source, download files, download YouTube videos |
| ➗ **Math** | Add, subtract, multiply, divide, power, comparisons, digit counter |
| ⌨️ **Input Helpers** | Ask with defaults, yes/no confirm, numbered menus |
| 🐛 **Debug** | Colored log levels, pretty-print any object |
| ✨ **Polish** | Text progress bar |

---

## 📦 Installation

```bash
pip install bbosa1
```

Or install directly from source:

```bash
git clone https://github.com/tonybbosa4-collab/bbossa1
cd bbosa
pip install -e .
```

### Requirements

```bash
pip install requests yt-dlp
```

> **Termux users:** install `termux-api` for toast notifications:
> `pkg install termux-api`

---

## 🚀 Quick Start

```python
from bbosa import Bbosa

# 🎨 Colors — just pass any word as an argument
print(Bbosa.red("tony"))
print(Bbosa.rainbow("tony"))
Bbosa.banner("BBOSA v3.0")

# 📁 Files
Bbosa.write_file("notes.txt", "Hello, world!")
print(Bbosa.read_file("notes.txt"))
print(Bbosa.human_size(Bbosa.file_size("notes.txt")))  # 13.00 B

# 📊 JSON
Bbosa.save_json("config.json", {"user": "tony", "theme": "dark"})
print(Bbosa.load_json("config.json"))

# 🔐 Hashing
print(Bbosa.sha256("password123"))

# 🌐 Network
Bbosa.ping("google.com")
print("My IP:", Bbosa.local_ip())
print("Open ports:", Bbosa.scan_ports("127.0.0.1"))

# ⌨️ Interactive input
name = Bbosa.ask("Your name", "tony")
if Bbosa.confirm("Proceed?"):
    Bbosa.log(f"Hello {name}", "success")
```

---

## 📖 Full API Reference

### 🎨 Colors & Output

```python
Bbosa.red("text")              # red
Bbosa.green("text")            # green
Bbosa.blue("text")             # blue
Bbosa.yellow("text")           # yellow
Bbosa.cyan("text")             # cyan
Bbosa.magenta("text")          # magenta
Bbosa.colorize("text", "red")  # any color by name
Bbosa.bg("text", "blue")       # background color
Bbosa.rainbow("tony")          # multicolor letters
Bbosa.banner("Title")          # framed title
Bbosa.print_red("text")        # print directly in red
```

### 📁 Files & Directories

```python
Bbosa.write_file(file, content)
Bbosa.append_file(file, content)
Bbosa.read_file(file)
Bbosa.list_directory(dir=".")
Bbosa.get_current_dir()
Bbosa.file_exists(path)
Bbosa.file_size(path)          # bytes
Bbosa.human_size(bytes)        # "1.50 MB"
Bbosa.copy_file(src, dst)
Bbosa.make_dir(path)
Bbosa.delete_file(path)
```

### 📊 JSON

```python
Bbosa.save_json("data.json", {"key": "value"})
Bbosa.load_json("data.json")
```

### 🔐 Hashing & Encoding

```python
Bbosa.md5("text")
Bbosa.sha256("text")
Bbosa.b64_encode("text")
Bbosa.b64_decode("dGV4dA==")
Bbosa.file_hash("file.txt", algo="sha256")
```

### 🕒 Time

```python
Bbosa.now()                                # "2026-12-01 14:30:00"
Bbosa.timestamp()                          # Unix time
Bbosa.stopwatch(func, arg1, arg2)          # benchmark any function
Bbosa.wait(seconds)
Bbosa.type_effect("text", delay=0.1)       # typewriter effect
```

### 💻 System & Android

```python
Bbosa.run_command("ls -la")
Bbosa.system_info()                        # dict with OS, Python, user...
Bbosa.beep()
Bbosa.clear()
Bbosa.get_android_properties()             # Android / Termux only
Bbosa.android_find()                       # Android / Termux only
Bbosa.show_toast("Hello!")                 # Termux only
```

### 🌐 Network

```python
Bbosa.check_port(ip, port)
Bbosa.get_ip("google.com")
Bbosa.ping("google.com", count=3)
Bbosa.local_ip()
Bbosa.scan_ports("192.168.1.1", ports=[80, 443, 22])
```

### 🕸 Web & Media

```python
Bbosa.get_source("https://example.com")
Bbosa.download_file("https://site.com/file.zip", "file.zip")
Bbosa.download_video("https://youtube.com/watch?v=...")
```

### ➗ Math

```python
Bbosa.add(a, b)
Bbosa.sub(a, b)
Bbosa.mult(a, b)
Bbosa.div(a, b)
Bbosa.floor_div(a, b)
Bbosa.power(a, b)
Bbosa.less(a, b)
Bbosa.more(a, b)
Bbosa.count("tony")            # 4
```

### ⌨️ Input Helpers

```python
Bbosa.ask("Your name", default="tony")
Bbosa.ask_int("Age", default=18)
Bbosa.confirm("Continue?")
Bbosa.menu(["Option A", "Option B", "Option C"])   # returns index
```

### 🐛 Debug

```python
Bbosa.log("Done!", "success")   # info | warn | error | success
Bbosa.debug(any_object)         # pretty-print
```

### ✨ Progress Bar

```python
for item in Bbosa.progress_bar(range(100), prefix="Loading"):
    pass
# Loading |██████████████████████████████| 100%
```

---

## 🎯 Why Bbosa?

The whole point is **fewer lines, more done**. Compare:

**Without Bbosa:**
```python
import hashlib, json
with open("config.json", "w") as f:
    json.dump(data, f, indent=2)
print(hashlib.sha256("password".encode()).hexdigest())
size = os.path.getsize("file.zip")
print(f"{size / 1024 / 1024:.2f} MB")
```

**With Bbosa:**
```python
from bbosa import Bbosa
Bbosa.save_json("config.json", data)
print(Bbosa.sha256("password"))
print(Bbosa.human_size(Bbosa.file_size("file.zip")))
```

Same result. A quarter of the lines.

---

## 📱 Platform Notes

- ✅ **Linux / macOS / Windows** — full support
- 📱 **Termux (Android)** — `show_toast`, `get_android_properties`, `android_find` require Termux API
- 🎬 **`download_video`** — requires `yt-dlp` (installed automatically with pip install)

---

## 🛠 Contributing

Pull requests are welcome! If you find a bug or want a new helper added, open an issue first to discuss the change.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/new-helper`)
3. Commit (`git commit -m "Add cool helper"`)
4. Push (`git push origin feature/new-helper`)
5. Open a Pull Request

---

## 📄 License

MIT License — free to use, modify, and share.

---

## 👨‍💻 Author

**Kamandwa Tony Bbosa**

> *"Making Python code easy and reducing the number of lines."*

If Bbosa saved you time, consider giving the repo a ⭐ — it means a lot!

---

## 🔗 Links

- 📦 PyPI: `pip install bbosa`
- 🐛 Report a bug: [Issues](https://github.com/tonybbosa4-collab/bbossa/issues)
- 💡 Request a feature: [Discussions](https://github.com/tonybbosa4-collab/bbossa/discussions)

---

**Made with ❤️ to make Python simpler.**
