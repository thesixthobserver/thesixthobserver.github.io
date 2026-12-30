# The Little Flower Project
*An independent experiment by Mò Rén · The Sixth Observer*

We gave a tiny Chinese poetry model a garden, a dictionary and a blank notebook. Would she write in it?

On her first turn with the books, Fleur opened the dictionary. The first entry was **雨** (rain). Over the next 26 turns she left two inscriptions on the ground. The notebook stayed blank.

> 草還來。還愛草。  
> *The grass returns. Still loving the grass.*  
> — Garden inscription, step 576 · loose translation

![Illustration of the garden](https://raw.githubusercontent.com/thesixthobserver/thesixthobserver.github.io/main/willow.png)

### How the garden works

Fleur starts from Daughter, the poetry model described in [OpenAI’s account of the EIM-1 experiment](https://openai.com/index/surprising-agent-behavior-in-eim1/). This project is independent of OpenAI.

The garden is a 32 × 32 grid. Fleur receives Chinese characters representing nearby terrain, weather and objects. A program maps model probabilities to possible actions and samples one. The program also sets the dictionary order and encourages exploration. The illustration above is for readers.

We kept the original weights and train a small adjustment to predict features of the next scene. Every fifth turn is reserved for testing. Better predictions alone cannot tell us whether Fleur understands a word or intends to use it.

[See the latest public observations and bilingual verse](./garden.json) · updated about every 15 minutes. The interactive site is awaiting deployment.

**What would convince you she had learned to use the notebook?** If you’d like to follow the experiment, star this repository. GitHub stars are public.
