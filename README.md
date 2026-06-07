 🎭 Mad Libs Game (C)

A fun and interactive command-line Mad Libs game written in C! 🎉 Enter a few random words and watch a hilarious zoo-themed story come to life. 🦁🐧

---

## 🧠 How It Works

You'll be prompted to enter:
- 🎨 3 adjectives (descriptions)
- 🐾 1 noun (animal or person)
- 🏃 1 verb ending in `-ing`

The program plugs your words into a story template and prints a one-of-a-kind silly story! 😄

---

## 🖥️ Sample Output

```
Enter an adjective (description): gigantic
Enter a noun (animal or person): penguin
Enter an adjective (description): confused
Enter a verb (ending w/ -ing): breakdancing
Enter an adjective (description): speechless

Today I went to a gigantic zoo.
In an exhibit, I saw a penguin.
penguin was confused and breakdancing!
I was speechless!
```

---

## 🚀 Getting Started

### ✅ Prerequisites

- A C compiler (e.g., `gcc`)

### 🔨 Compile

```bash
gcc main.c -o main.exe
```

### ▶️ Run

```bash
./main.exe
```

---

## 📁 File Structure

```
.
├── main.c  # 🎮 Main source file
├── main.exe # Executable file
└── README.md   # 📖 This file
```

---

## 📝 Notes

- 🔒 Input is read using `fgets` to safely handle spaces in words.
- ✂️ Newline characters from input are stripped automatically.
- 📏 Each input buffer is capped at 50 characters.

---

## 👤 Author

**Makkena Vennela**
Built with ❤️ and a love for silly stories!
