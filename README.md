# git-commit-greenhouse

A little pixel greenhouse where each of your git projects is a pot plant, and it grows from your commits.

![The greenhouse in the morning, with twelve plants on two shelves](docs/day.png)

Point it at the folder you keep your projects in. It finds every git project inside and puts each one on a shelf. It only ever reads your projects and never changes them. It doesn't need an account or the internet.

## What the plants are telling you

| In the greenhouse | In your project |
|---|---|
| A bigger plant | More commits in total. Plants never shrink. |
| Flowers | Commits in the last 14 days |
| Weeds in the pot | Files you've changed but not committed |
| Fruit | Commits you haven't pushed |
| Drooping | More than a week without a commit |
| Grey and asleep | 8 weeks without a commit. It wakes up on the next one. |

When you commit, the watering can comes over and waters the plant. When you push, the fruit drops into the basket. Nothing ever dies.

Click a plant to see its last commit and what needs doing, and to open its folder.

The light follows the time of day, so it gets dark in there when it gets dark outside.

![The same greenhouse at night](docs/night.png)

## Which language grows what

| Language | Plant | Language | Plant |
|---|---|---|---|
| Blood | Caladium | C and C++ | Bonsai |
| Python | Snake plant | Godot | Monstera |
| JavaScript | Sunflower | Ruby | Rose bush |
| TypeScript, Vue, Svelte | Hydrangea | PHP | Allium |
| Rust | Cactus | HTML and CSS | Daisies |
| Go | Fern | Shell | Aloe |
| Swift | Tulips | C# | Lavender |
| Java and Kotlin | Coffee tree | Anything else | Pothos |

A project's language is the one with the most code in it. Its pot comes from its name, so it always gets the same one. You can see every plant at every stage on [one big sheet](docs/species.png).

## Running it

You need [Blood](https://github.com/anomalyco/blood) 0.0.28 and git. It's been built and tested on an Apple silicon Mac.

```sh
git clone https://github.com/ericliswan/git-commit-greenhouse.git
cd git-commit-greenhouse
blood build -o greenhouse
./greenhouse ~/projects
```

Swap `~/projects` for your own folder. If you leave it out, it uses the folder you're in.

| Command | What it does |
|---|---|
| `greenhouse [folder]` | Opens the greenhouse |
| `greenhouse --float [folder]` | Puts a single shelf on your desktop |
| `greenhouse --list [folder]` | Prints your projects as text |
| `greenhouse --picture out.png [folder] [hour]` | Saves a picture, at any hour from 0 to 24 |
| `greenhouse --species out.png` | Saves the sheet of every plant |

In the window, the arrow keys move between plants, Enter opens the folder, Escape closes the card, and Page Up and Page Down change page.

### On your desktop

![A single shelf of plants with nothing behind it](docs/shelf.png)

`--float` is just a shelf, with no window around it. It stays on top of your other windows and shows up to 8 plants at a time. Drag it wherever you like, and close it with the cross at the end of the shelf. It never takes over the keyboard, so the keys above don't work here.

## Good to know

- It looks for projects up to 3 folders deep, and skips hidden folders and `node_modules`.
- Worktrees and submodules don't get their own plant.
- It checks your projects every 4 seconds while you're using it, and every 15 seconds when you're not.
- Fruit goes by your last fetch or push, because it never goes online to check. Projects without a remote don't grow any.

## Working on it

```sh
blood check
blood lint
blood test
```

There are no image files behind the art. Every plant, pot and letter is drawn by code: `species.blood` has the plants, `pot.blood` the pots, `room.blood` the greenhouse and `light.blood` the time of day. `reader.blood` is the only part that runs git.
