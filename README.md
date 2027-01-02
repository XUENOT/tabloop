<p align="center">
  <img src="./assets/tabloop.svg" alt="Tabloop · Codex skill" width="840">
</p>

<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a>
  &nbsp; · &nbsp; <a href="#install">Install</a> &nbsp;·&nbsp; <a href="#give-it-a-try">Try it</a> &nbsp;·&nbsp; <a href="./skills/tabloop/SKILL.md">Read the skill</a>
</p>

Ever notice how the sentence Codex suggests before you hit Enter is sometimes more useful than the answer you get after?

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

If Codex guesses what you were about to say, hit <kbd>Tab</kbd> to accept the suggestion. If it goes off the rails halfway through, delete that bit and finish the thought yourself. Hit <kbd>Enter</kbd> whenever you feel like it.

You only need to type `$tabloop` once per chat. It works in whatever language you write in.

Oh, and if you’ve been staring at an empty box for a while, try typing a few words. Codex makes those predictions on its own (in Codex clients that support inline prompt suggestions). Tabloop has no say in when they show up.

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
