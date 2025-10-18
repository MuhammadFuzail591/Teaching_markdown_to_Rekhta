# Markdown Syntax Guide


## How it Works

![alt text](image.png)

## 1. Headings

### Syntax

```markdown
# Heading 1

## Heading 2

### Heading 3

#### Heading 4
```

### Output

# Heading 1

## Heading 2

### Heading 3

#### Heading 4

---

## 2. Text Formatting

### Syntax

```markdown
**bold text**  
_italic text_  
**_bold and italic text_**  
~~strikethrough~~
```

### Output

**bold text**

_italic text_

**_bold and italic text_**

~~strikethrough~~

---

## 3. Lists

### Unordered List

```markdown
- Item 1
- Item 2
  - Sub-item 2.1
  - Sub-item 2.2
```

### Output

- Item 1
- Item 2

  - Sub-item 2.1
  - Sub-item 2.2

---

### Ordered List

```markdown
1. Step One
2. Step Two
   1. Sub-step
```

### Output

1. Step One
2. Step Two
   1. Sub-step

---

## 4. Links

### Syntax

```markdown
[Open GitHub](https://github.com)
```

### Output

[Open GitHub](https://github.com)

---

## 5. Images

### Syntax

```markdown
![Alt text](https://via.placeholder.com/150)
```

### Output

![Alt text](https://images.unsplash.com/photo-1760633326190-da0366d35b6a?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&q=80&w=764, 'this is tooltip')

---

## 6. Code

### Inline Code

```markdown
Use the `npm install` command to install dependencies.
```

### Output

Use the `npm install` command to install dependencies.

---

### Code Block

<pre>
```js
function greet(name) {
  console.log("Hello, " + name);
}
greet("Fuzail");
```
</pre>

### Output

```js
function greet(name) {
  console.log('Hello, ' + name)
}
greet('Fuzail')
```

---

## 7. Blockquotes

### Syntax

```markdown
> "Code is like humor. When you have to explain it, it’s bad."
```

### Output

> "Code is like humor. When you have to explain it, it’s bad."

---

## 8. Tables

### Syntax

```markdown
| Name   | Role      |
| ------ | --------- |
| Fuzail | Developer |
| Sara   | Designer  |
```

### Output

| Name   | Role      |
| ------ | --------- |
| Fuzail | Developer |
| Sara   | Designer  |

---

## 9. Horizontal Line

### Syntax

```markdown
---
```

### Output

---

## 11. Comments (Not Rendered)

### Syntax

```markdown
<!-- This is a comment and won’t appear in rendered Markdown -->
```


## Resources

https://www.markdownguide.org/cheat-sheet/