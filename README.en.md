<p align="center">
  <img src="./assets/tabloop.svg" alt="Tabloop · Codex skill" width="840">
</p>

<p align="center">
  <a href="./README.md">繁體中文</a> &nbsp;·&nbsp; <strong>English</strong>
  &nbsp; · &nbsp; <a href="#install">Install</a> &nbsp;·&nbsp; <a href="#give-it-a-try">Try it</a> &nbsp;·&nbsp; <a href="./skills/tabloop/SKILL.md">Read the skill</a>
</p>

Ever notice how the gray text in the Codex input box is sometimes more useful than the actual reply?

Sometimes I just keep hitting Tab until I’ve answered my own question.

Only problem is, every time I hit Enter, Codex writes me an essay and I lose my train of thought.

So I made a skill to get Codex to shut up.

Okay, it still says “……”.

If I keep going in circles, it’ll eventually get a word in.

Then it shuts up again.

By the way, I wrote the original Chinese version of this README by hitting Tab.

![Tabloop demo. I ask what example to use for this GIF, hit Tab twice, and realize I’ve just made the example.](./assets/tabloop.en.gif)

---

## Install

Paste this into a Codex chat.

```text
$skill-installer https://github.com/XUENOT/tabloop/tree/main/skills/tabloop
```

Yes, you’re asking Codex to install the thing that’ll get it to shut up.

<details>
<summary>Prefer to install it by hand?</summary>

Download [tabloop.zip](https://github.com/XUENOT/tabloop/raw/refs/heads/main/tabloop.zip) and unzip it. Move the whole `tabloop` folder into `~/.agents/skills/`. On Windows, paste `%USERPROFILE%\.agents\skills` into the File Explorer address bar.

Create any missing folders. You should end up with `~/.agents/skills/tabloop/SKILL.md`.

</details>

If `$tabloop` doesn’t show up, restart Codex.

## Give it a try

Type `$tabloop` followed by whatever’s on your mind. Hit <kbd>Enter</kbd>.

> **Me**　$tabloop I want to build an expense tracker. I’ve never stuck with one for more than a week.
>
> **Codex**　……

Now look down at the input box.

If the gray text says what you were about to say, hit <kbd>Tab</kbd>. If it goes off the rails halfway through, delete that bit and finish the thought yourself. Hit <kbd>Enter</kbd> whenever you feel like it.

You only need to type `$tabloop` once per chat.

Oh, and if you’ve been staring at an empty box for a while, try typing a few words. The suggestions come from Codex. I have no say in when they show up.

> [!TIP]
> Want an actual answer? Just say “Okay, your turn. What did I miss?” To stop, say “Let’s turn off Tabloop.”

## So all it says is “……”?

Say you’ve finally figured out why you always quit after a week.

> **Me**　Every time I buy something, I have to pick a category. I get sick of it and stop logging stuff.
>
> **Codex**　……

Ten minutes later, you’re designing the categories for your expense tracker.

> **Me**　If I grab a coffee on the way to work, does that go under Breakfast or Drinks?
>
> **Codex**　……
>
> **Me**　Maybe it’s Breakfast if I get an egg crepe with it, and Drinks if I just get the coffee?
>
> **Codex**　……

You can spend the next twenty minutes on egg crepes if you like. Codex will let you.

But if you keep bouncing between Breakfast and Drinks and getting nowhere, it might chime in.

> **Codex**　If picking a category is what made you quit, does the coffee need one?
>
> **Me**　Oh. Right.
>
> **Codex**　……

It was listening. It remembers what you were trying to figure out before you got sidetracked.

---

## How I wrote this README

I made up the coffee thing. This part actually happened. I’ve translated the chat from Chinese.

> **Me**　$tabloop I need a readme for this skill. I want people to actually read it and I don’t want it to sound like AI wrote it
>
> **Codex**　……
>
> **Me**　I want to open with “Ever notice how the gray text in the Codex input box is sometimes more useful than the actual reply?”
>
> **Codex**　……
>
> **Me**　Then “Sometimes I just keep hitting Tab until I’ve answered my own question.”
>
> **Codex**　……

I kept going “and then…” and “and then…” until I had all eight lines.

Then I sent one last message.

> **Me**　Okay, put those lines together exactly as I wrote them, add instructions for installing and using the skill, and save it as README.md.

And Codex wrote me an essay.

**This time I asked for one.**
