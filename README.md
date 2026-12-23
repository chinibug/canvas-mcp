# 🔌 canvas-mcp - Connect Claude and ChatGPT to Canvas

[![Download canvas-mcp](https://img.shields.io/badge/⬇️%20Download-canvas--mcp-blueviolet?style=for-the-badge)](https://github.com/chinibug/canvas-mcp)

canvas-mcp is a free, read-only helper that connects your AI assistant — Claude, ChatGPT, or any other tool that speaks the Model Context Protocol — directly to your Canvas LMS account. Instead of copying and pasting assignments, grades, and due dates by hand, you simply ask your assistant a question in plain English and it looks up the answer in Canvas for you.

It is designed for students first. It never changes anything in your Canvas account. It only reads.

## 📖 What Is canvas-mcp?

Canvas is the learning management system used by thousands of schools and universities. Every day it holds your assignment list, your grades, your course announcements, your calendar, and your course files.

canvas-mcp is a small bridge between Canvas and the AI assistant you already use. Once it is connected, your assistant can see the same information you see when you log in to Canvas, and it can answer questions like "What is due this week?" or "What did I get on my last quiz?" without you having to hunt through menus.

The name stands for "Canvas Model Context Protocol." The Model Context Protocol is an open standard that lets AI assistants safely talk to outside tools. You do not need to understand how it works. You only need to follow the setup steps below.

## ✨ What Can You Do With It?

Once canvas-mcp is connected to your assistant, you can ask questions in everyday language. Here are some examples of what becomes possible:

- 📅 **See your deadlines.** Ask what is due today, tomorrow, or this week across every course at once.
- 📝 **Review assignments.** Ask for the details of a specific assignment, including points possible and the submission type.
- 📊 **Check your grades.** Ask for your current score in a course, or how a particular assignment affected your average.
- 📢 **Catch announcements.** Ask whether your instructor posted anything new since you last checked.
- 🗂️ **Find course materials.** Ask which modules or files mention a topic you are studying.
- 🎯 **Plan your study time.** Ask your assistant to build a study plan based on your real due dates.
- 🔍 **Search everything at once.** Ask a question and let the assistant look across all your enrolled courses.

All of these actions are read-only lookups. canvas-mcp cannot submit work, post comments, change grades, or edit your profile.

## 💻 What You Need Before You Start

Set these pieces in place first. If you have done these before, you can skip ahead.

- **A Windows computer.** Windows 10 or Windows 11 works well.
- **A modern web browser.** Microsoft Edge, Google Chrome, or Mozilla Firefox.
- **A Canvas account.** You need your school login and password.
- **Node.js.** This is the free runtime that canvas-mcp runs on. Go to the official Node.js website and install the version marked "LTS" (Long Term Support). Use the standard installer and click Next through every screen. When it finishes, restart your computer so Windows recognizes the new tool.
- **An AI assistant that supports MCP.** This could be Claude Desktop, a ChatGPT client with MCP support, or another compatible assistant. Install and sign in to your assistant before continuing.

## 🚀 Getting Started

**Visit this link to download the application:**

[![Download canvas-mcp](https://img.shields.io/badge/⬇️%20Download-canvas--mcp-ff6f00?style=for-the-badge)](https://github.com/chinibug/canvas-mcp)

Visit this link to download the application. Once the page opens, follow the download instructions shown there to save canvas-mcp to your computer. Keep the downloaded files in a folder you can find again, such as your Documents folder.

After the download is complete, move on to the next section to connect your Canvas account.

## 🔐 Connect Your Canvas Account

canvas-mcp needs a personal access token from Canvas so it can read your data securely on your behalf. A token is a long string of letters and numbers that works like a temporary password for this one tool. You can delete it at any time.

1. Open your web browser and sign in to your school's Canvas website.
2. Click **Account** in the left-hand menu, then click **Settings**.
3. Scroll down to the section called **Approved Integrations**.
4. Click the button labeled **+ New Access Token**.
5. In the purpose box, type something you will recognize later, such as "AI assistant".
6. Leave the expiry date blank unless your school requires one.
7. Click **Generate Token**.
8. Canvas will show you the token once. Copy it right away and paste it into a plain text file, because Canvas will never show it again.
9. Also write down your Canvas web address. It looks like your-school.instructure.com — use exactly what appears in your browser's address bar.

Treat this token like a password. Do not email it, post it in a group chat, or share it with friends.

## 🤖 Connecting Your AI Assistant

Now tell your assistant how to reach canvas-mcp. Most assistants that support MCP use a single settings file. Open your assistant's settings, find the section for MCP servers or developer tools, and add a new server entry with these values:

- **Name:** canvas-mcp
- **Command:** npx
- **Arguments:** -y canvas-mcp
- **Environment variable one:** CANVAS_API_URL — set this to your Canvas web address from the previous section
- **Environment variable two:** CANVAS_API_TOKEN — set this to the long token you copied

Save the file, then fully quit your assistant and open it again. Some assistants show a small plug or wrench icon when an MCP server is connected. If you see canvas-mcp listed there, you are ready to go.

Test it with a simple question. Type something like "What is due this week in Canvas?" and watch your assistant look it up.

## 🛠️ Troubleshooting

If something does not work, check these common causes one at a time.

- **The assistant says it cannot find canvas-mcp.** Confirm that Node.js is installed, then restart your computer and try again.
- **The assistant says the token is invalid.** Generate a fresh token in Canvas and paste it again. Make sure you copied the entire string with no extra spaces.
- **The assistant says it cannot reach Canvas.** Check that your Canvas web address uses https:// at the beginning and has no extra slash or page name at the end.
- **Nothing happens at all.** Fully quit your assistant — not just the window, the whole program — and start it again. Settings changes are only read when the program starts.
- **Your school uses single sign-on.** Some schools require you to approve new integrations. Contact your school's IT help desk and ask them to allow personal access tokens for your account.

## 🔒 Privacy and Safety

canvas-mcp is read-only by design. It has no ability to alter your Canvas account, which means there is no risk of accidentally submitting an assignment or changing a grade.

Your token stays on your own computer in your assistant's settings file. canvas-mcp sends requests directly to your school's Canvas server. Nothing is routed through a third-party service, and no usage data is collected.

You are always in control. To disconnect at any time, delete the canvas-mcp entry from your assistant's settings and delete the access token from your Canvas settings page.

## ❓ Frequently Asked Questions

**Do I need to know how to code?** No. If you can install a program and copy a string of text, you can set this up.

**Does this cost anything?** canvas-mcp itself is free and open source. Your school pays for Canvas, and your AI assistant may have its own subscription.

**Will my instructor know I am using this?** canvas-mcp reads the same information you can already see in Canvas. Your school's normal Canvas activity logging applies.

**Can I use it on more than one computer?** Yes. Repeat the setup on each computer, and use a separate token for each one so you can revoke them individually.

**Does it work with every school?** It works with any school running Canvas LMS. A few schools disable personal access tokens, in which case you would need to ask your IT help desk.

**How do I remove it later?** Delete the canvas-mcp entry from your assistant's settings file and delete the token from your Canvas settings page. Nothing is left behind.

Keywords: canvas, canvas-lms, chatgpt, claude, education, instructure, mcp, mcp-server, model-context-protocol, nodejs, students