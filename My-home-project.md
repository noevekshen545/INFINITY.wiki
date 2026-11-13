Good afternoon, ladies and gentlemen! I finally decided to post my small project on GitHub and I would like to hear your opinion about my application. Don't judge me harshly: I've been using AI throughout development. Somewhere, of course, he ruled with his hands, and used mostly free models that were given on OpenCode, and after the release of Qwen 3.8, Flash used AI locally.

I know that there are a lot of bugs and flaws in the application, and maybe there are illogical moments. I don't claim to be the best programmer in the world — I'm not a programmer at all. It's just that, given the fact that there are massive blockages now, I decided to create an application that will work offline and act as a file and media manager on my local network.

What can the app do? It is written in Python, there are modules in Rust, but there are few of them. And so on by modules:

, The notes module
I tried to make my own replacement for Obsidian, built the AI functions directly into the notes and made, in my opinion, a fairly powerful module. It's up to you to judge, of course. Listing the functionality of the notes module is a separate article. From the base:

Markdown, graph of connections, AI assistant.

Attaching files and attachments.

Generating custom templates from "naked" data (example: a user added a shopping list to a note, and the AI designed it as beautiful HTML). It's all built—in and optional: if you don't need it, don't do it, use it .md.

Export and import.

Laya is a sensational piece for semantic connections of notes.

Recording recognition: If someone recorded from a voice recorder, it can be recognized in text. And, of course, voice memos.

Collaboration mode, if there are several users inside the local network.

About the notes, I think that's enough.

, Media module
Music, photos, movies with auto-splitting of TV series by series.

Built-in web torrent, so you can add a torrent and immediately listen or watch. Naturally, downloaded torrent files end up in the general database and are sorted themselves.

You don't have to talk much about the media module: you can select one or many songs in a couple of clicks and pack them into a torrent to share with others. This also works with videos (movies, TV series).

Recognition of song lyrics using local AI. If there are a lot of songs, we put them on at night, we need a powerful computer (but I haven't done parsing from the Internet yet).

, The ZIM module
This is an analog of Kiwix, even built on its library.

It has a built-in AI assistant: explain the article, etc., you can ask some questions about the article.

Voice acting, translation.

Flashcards in order to test your knowledge (if someone is teaching something), write out the facts.

Export and import to various formats and other features. Naturally, everything is tied to AI (where is it without it now).

The purpose of this application is to provide yourself with a local knowledge base and to keep everything concentrated in one place. I tried adding 350 GB of ZIM files: everything works and it doesn't even slow down.

, The books module
Similar functionality as that of ZIM: a reader, voice acting, translation and other things. It can support the entire archive (I connected 1.4 TB books to Filibusters, but I did the index for a long time). One of the unusual things is that there is a book generator, but it seems to be just a reader with great functionality. Until I remembered: the highlighted text can be sent to notes from both the ZIM module and books.

, Agent module
I built it based on Hermes. I wrote my own UI and integrated it into the system. Why is that? I tried to do my own thing, but I realized that it was useless: when Hermes develops 3+ thousands of people, I alone will not catch up with them in terms of functionality and capabilities. Therefore, I made my own UI so that you can just communicate by voice, and a functional chat.

Also interesting: I took a chip from DeepSeek Harness and created a plugin system. The agent can create plugins in the UI, and they connect without reloading the page. If anyone watched about DeepSeek Harness and saw a demo or video where they launched a rocket on the page, you can do the same thing here.

, News, weather and currency exchange rate module
The only module that takes information from the Internet and depends on it. Well, here I wanted all the information to be at hand and collected in one place, and the AI also owns all the information and new data.

Vector database and AI engines
There is a Qdrant module (vector base, technical part of the system). You can connect custom vector engines, STT, TTS, and, of course, LLM models. Built-in engine llama.cpp . Everything starts at the touch of a button: you select the path to the model and the "Start" button — the system will pick up everything you need on its own. There is also a UI panel with settings, so as not to fumble in the console with commands.

, Other system modules
The admin panel and the social network. It has its own social network if there are many PCs somewhere in the company and you need to communicate with each other.

The file manager. Its own, isolated by profiles, with the ability to give AI tasks for sorting and cleaning.

The extension system. A full-fledged system: you can create extensions by hand or through AI (a built-in mini-agent designed to work with extensions). You can change anything in the system using them and even create your own new module without going into the code. There is a sandbox of extensions and other protective mechanisms.

The Apps module. You can add applications both in Windows and in windows (like WinBox): like HTML, iframe, and Python applications (even runs its own server, if necessary).

The Docker module. The graphical shell for Docker, similar to Portainer, is also integrated into the system and interacts with it.

The education module. The AI generates a course on a given topic and accompanies you in learning and studying the course. You can also add material from where the AI will take information for the course. There's not much to tell here.

The search engine. The usual search for all modules and vector search. Attaching search results, auto-searching AND information from local modules, etc. In
<img width="1920" height="1080" alt="2026-11-06_16-18-27" src="https://github.com/user-attachments/assets/763b08a3-876b-40d1-a5cc-d311688e4cfa" />
<img width="1920" height="1080" alt="2026-11-06_16-18-50" src="https://github.com/user-attachments/assets/4a755e50-33bd-4818-a9da-7af9d3b8ce11" />
<img width="1920" height="1080" alt="2026-11-06_16-19-05" src="https://github.com/user-attachments/assets/7046d967-8645-45b5-8c07-3c9d8fff3b76" />
<img width="1920" height="1080" alt="2026-11-06_16-19-17" src="https://github.com/user-attachments/assets/4867357b-a749-4faa-9ee6-654911c98bf6" />
<img width="1920" height="1080" alt="2026-11-06_16-19-58" src="https://github.com/user-attachments/assets/a667696a-88b6-47d5-b92a-8d54cb3a4977" />
<img width="1920" height="1080" alt="2026-11-06_16-20-21" src="https://github.com/user-attachments/assets/26181089-8251-422a-b023-68e65fd13dbe" />
<img width="1920" height="1080" alt="2026-11-06_16-20-34" src="https://github.com/user-attachments/assets/d96605ba-f10c-475c-b279-6e03534db53a" />
<img width="1920" height="1080" alt="2026-11-06_16-20-44" src="https://github.com/user-attachments/assets/980e12dc-f0f9-4a75-af73-c5757691f3e8" />
<img width="1920" height="1080" alt="2026-11-06_16-21-09 (1)" src="https://github.com/user-attachments/assets/f4f33601-f77f-420c-8531-be21aa14e8c1" />
<img width="1920" height="1080" alt="2026-11-06_16-21-09" src="https://github.com/user-attachments/assets/ee7ac397-1973-40b2-b24e-197c3f756975" />
<img width="1920" height="1080" alt="2026-11-06_16-22-06" src="https://github.com/user-attachments/assets/7a93eb71-53e7-450d-8b1f-673adf472705" />
<img width="1920" height="1080" alt="2026-11-06_16-22-49" src="https://github.com/user-attachments/assets/f6a76e30-ab13-4245-9766-8a6aefb31643" />
<img width="1920" height="1080" alt="2026-11-06_16-23-17" src="https://github.com/user-attachments/assets/1eb6b97a-bc50-4864-831e-6d392bbf0ce2" />
<img width="1920" height="1080" alt="2026-11-06_16-24-34 (1)" src="https://github.com/user-attachments/assets/ae1668f4-9465-48f5-a478-2bcb84247e82" />
<img width="1920" height="1080" alt="2026-11-06_16-24-34" src="https://github.com/user-attachments/assets/a94f090e-466b-473b-9495-28219ac551f9" />
<img width="1920" height="1080" alt="2026-11-06_16-24-56" src="https://github.com/user-attachments/assets/185047d8-ba05-463b-8ed3-5f46848eeed1" />
<img width="1920" height="1080" alt="2026-11-06_16-25-21" src="https://github.com/user-attachments/assets/8f5b9e67-dd3a-4b13-a0ac-d3230b648042" />
<img width="1920" height="1080" alt="2026-11-06_16-26-10" src="https://github.com/user-attachments/assets/92bf5bfd-e8c3-4e8c-9650-a7d55793adae" />
<img width="1920" height="1080" alt="2026-11-06_16-26-28" src="https://github.com/user-attachments/assets/bff837bf-cba8-4e8d-a32e-f20d8b18c508" />

general, here are the screenshots waiting for your opinion. Thanks for attention.
<img width="1920" height="1080" alt="2026-11-06_15-55-28" src="https://github.com/user-attachments/assets/c34f7609-bd73-45a5-ab66-0e8c6a0f4dce" />
<img width="1920" height="1080" alt="2026-11-06_16-09-52" src="https://github.com/user-attachments/assets/17e79e32-a11f-4584-a4a3-687eb592a0fe" />
<img width="1920" height="1080" alt="2026-11-06_16-10-42" src="https://github.com/user-attachments/assets/2ca0bc57-8f8a-4fcc-9020-e34aa8912823" />
<img width="1920" height="1080" alt="2026-11-06_16-11-17" src="https://github.com/user-attachments/assets/cba5f84f-8201-4503-a87e-01d7336cd5cc" />
<img width="1920" height="1080" alt="2026-11-06_16-11-46" src="https://github.com/user-attachments/assets/f0cdcd66-57a0-48e3-b9a4-9735ddebaa00" />
<img width="1920" height="1080" alt="2026-11-06_16-12-03" src="https://github.com/user-attachments/assets/45e50869-064d-4648-bafa-36b1299bedf2" />
<img width="1920" height="1080" alt="2026-11-06_16-12-35" src="https://github.com/user-attachments/assets/fea2e49a-9210-492a-8942-4a1465c90349" />
<img width="1920" height="1080" alt="2026-11-06_16-12-43" src="https://github.com/user-attachments/assets/074bb3e4-4729-45a6-be28-96c69049bc80" />
<img width="1920" height="1080" alt="2026-11-06_16-12-53" src="https://github.com/user-attachments/assets/aef589c1-7067-45d6-b999-5ac47aa721b7" />
<img width="1920" height="1080" alt="2026-11-06_16-13-14" src="https://github.com/user-attachments/assets/a6b2d670-7e79-45b7-a7c9-24d97e82a2cc" />
<img width="1920" height="1080" alt="2026-11-06_16-13-29" src="https://github.com/user-attachments/assets/3cb3e393-593a-45e3-af99-f1f39a311e32" />
<img width="1920" height="1080" alt="2026-11-06_16-13-38" src="https://github.com/user-attachments/assets/42b51187-e274-4cf1-b7c4-9a4296cab648" />
<img width="1920" height="1080" alt="2026-11-06_16-13-49" src="https://github.com/user-attachments/assets/432c8268-e4b5-4a31-ae58-3b876725996c" />
<img width="1920" height="1080" alt="2026-11-06_16-14-07" src="https://github.com/user-attachments/assets/0a745209-9e91-4cd4-812f-8ad0cdd8d764" />
<img width="1920" height="1080" alt="2026-11-06_16-14-35" src="https://github.com/user-attachments/assets/e2cf4403-53e0-4006-9f74-e1a94ba47c64" />
<img width="1920" height="1080" alt="2026-11-06_16-15-09" src="https://github.com/user-attachments/assets/b3076219-f551-4dff-a8dd-d7ee3864a53f" />
<img width="1920" height="1080" alt="2026-11-06_16-15-19" src="https://github.com/user-attachments/assets/5b46d608-39e4-4a26-8871-981788799082" />
<img width="1920" height="1080" alt="2026-11-06_16-16-07" src="https://github.com/user-attachments/assets/a2c58222-b4a7-4a9f-9f44-1bc4c70484c4" />
<img width="1920" height="1080" alt="2026-11-06_16-17-06" src="https://github.com/user-attachments/assets/f1bb7864-4d27-403b-a48d-c0798d4cd33b" />
<img width="1920" height="1080" alt="2026-11-06_16-17-24" src="https://github.com/user-attachments/assets/82421360-196c-49f6-b522-5c4bee1b8882" />
<img width="1920" height="1080" alt="2026-11-06_16-17-37" src="https://github.com/user-attachments/assets/cebf3cae-8358-465d-b58b-f8b05ffc0d79" />
<img width="1920" height="1080" alt="2026-11-06_16-17-53" src="https://github.com/user-attachments/assets/797dd250-8114-4705-a204-df71e4d26bce" />
<img width="1920" height="1080" alt="2026-11-06_16-18-07" src="https://github.com/user-attachments/assets/cfcabc7d-be8d-4794-b386-27914def76b7" />
