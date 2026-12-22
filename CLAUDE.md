# Foxies: notes for Claude Code

A kids' game designed by a kid for her sister Ava. The young designer describes features out loud and her parent relays them. Keep changes playful, simple, and iPad-friendly.

## Tech

- Everything lives in one file, `index.html`: one `<canvas>` with a fixed logical size of 1024×768, scaled to fit the screen. There is no build step and there are no dependencies.
- Hosted on GitHub Pages. The kids play it in iPad Safari, so touch is the main input. Mouse and keyboard must keep working too.
- Input uses Pointer Events. Every frame rebuilds a `hits` list of tap regions with `hit(x,y,w,h,fn,opts)`, and later entries win. `opts.drag` makes a region draggable.
- Progress is saved to localStorage under the key `foxies`, wrapped in try/catch (see `saveData()`).
- Sounds are synthesized with Web Audio in `snd(type)`.
- The art style is thick black marker outlines with flat colors, matching the young designer's drawings. Helpers: `rr`, `circ`, `ell`, `poly`, `cloud`, `heart`, `star`, `eye`, `cheek`, `emo` (emoji).

## Main pieces

- `S` holds global state: month, scene (`outside` / `inside` / `trip`), sleep timer, naughty list, elf, leprechauns, and more.
- `chars` are the girl, the boy, Isa (girl fox, with eyelashes) and Buddy (boy fox). The player picks one; the rest are run by the game. The girl pets Isa and the boy pets Buddy (`PAIR`).
- Bedtime: night triggers `startSleep()`. Everyone sleeps in their beds or pet beds while a 100-second countdown ticks at 4× speed. Time is frozen while they sleep.
- Months: a holiday for every month. Costumes come off when the month changes.
  - December: Santa hats, snowmen, the elf on a shelf (draggable only at night, can be moved outside through the door), and Santa tiptoeing in while everyone sleeps.
  - March: the leprechaun trap on the pencil table, and 100 leprechauns once one is caught.
  - October: the twins' birthday party with guests, then Halloween.
- Car trips: tap the car to go to `DESTS` (Fun Park, Museum, Park, Drink Shop, Restaurant). `S.ride` covers swings, the slide, the bench, seats, the Ferris wheel and the roller coaster.

- Grown-ups menu: the ⚙️ button next to the sound button opens `S.overlay='grownups'`. "Send the leprechauns home" (`sendLepsHome()`) clears all leprechaun state. "Start over" (`resetGame()`) needs two taps within 4 seconds, then deletes the `foxies` save and reloads.

## Rules from the designer

- Foxes are orange, named Isa and Buddy. The birds are blue.
- Touching the elf in the daytime, or an object it is hidden on, puts that character on the naughty list. You get off by "listening" (doing Santa's task).
- No copyrighted characters or brands: there is a "Fun Park" instead of Disneyland, original superhero costumes, and "rainbow cereal".

## Workflow

Make small changes to `index.html`, check it in a browser at iPad size (1024×768 landscape), then commit and push. GitHub Pages redeploys automatically.
