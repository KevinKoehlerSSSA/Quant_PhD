# Session 8 lab: checking the critique

Cremaschi, Rettl, Cappelluti & De Vries (2025), "Geographies of Discontent: Public Service Deprivation and the Rise of the Far Right in Italy", use a difference-in-differences design: a 2010 reform affected Italian municipalities below 5,000 inhabitants (3,000 in mountain areas), and the far-right vote grew more in those municipalities afterwards.

Jesse Frederik ([jessefrederik.com/cremaschi](https://jessefrederik.com/cremaschi/)) argues that this is not an effect of the reform but a **size gradient**: far-right support was growing faster in small towns than in large ones anyway, and because the reform hit only small towns, the DiD picks up that gradient.

In this lab you check the critique with one plot. We develop the prompt together in class.

The data are in [`cremaschi_panel.csv`](cremaschi_panel.csv), prepared from the authors' replication package. It has one row per municipality and national election (2001, 2006, 2008, 2013, 2018).

Work in pairs. After the lab, add one line to your `log.md`: something the agent got wrong, or claimed to have done, and how you caught it.

---

## Step 1: data and working directory

Download [`cremaschi_panel.csv`](cremaschi_panel.csv) into the `Data` folder of your course project folder. Then check in the R console that R is looking at the course folder:

```r
getwd()                 # should print the path to your course folder
list.files("Data")      # should list cremaschi_panel.csv
```

If `getwd()` points somewhere else, set it to your course folder:

```r
setwd("~/Documents/Quant_PhD")   # Mac/Linux: replace with the path to your folder
```

> **Windows users:** R does not accept single backslashes in paths. Either use forward slashes, `setwd("C:/Users/yourname/Documents/Quant_PhD")`, or double the backslashes, `setwd("C:\\Users\\yourname\\Documents\\Quant_PhD")`. Copying the path from File Explorer gives single backslashes, so change them before running the line.

If you opened the course as an RStudio project (`.Rproj`), the working directory is already set.

## Step 2: OpenCode in the same folder, with the current AGENTS.md

OpenCode must work in the same folder as R, otherwise it will not find `Data/` and will write the script somewhere else.

- **Terminal (RStudio Terminal tab):** type `pwd` and check that it prints your course folder. If not, move there with `cd` (for example `cd ~/Documents/Quant_PhD`) and start `opencode` again.
- **Desktop app:** open the course folder as the project.

Make sure you use the current version of `AGENTS.md`. To be sure, download [the one in this repository](AGENTS.md) and overwrite your local copy in the course folder. Then type `/new` in OpenCode so that it starts a new session and reads the new file.

## Step 3: from the critique to a plot

We answer these questions together in class before writing the prompt:

1. How could we check the critique?
2. Given the DiD logic, what would we like to see? First: what changes?
3. How can we look at this graphically? What decides treatment status?
4. What would we expect to see if the authors' argument held?
5. What would the prompt be?

## Step 4: run the prompt

Paste the prompt into OpenCode. Use *Plan* mode first (`Shift+Tab` in the terminal, `Tab` in the desktop app), read the plan, then switch to *Build* and let it run.

```text
Write scripts/lab_did.R. Load Data/cremaschi_panel.csv (Cremaschi et al. 2025): one row per municipality (id) and national election (year: 2001, 2006, 2008, 2013, 2018); treated = 1 if affected by the 2010 reform; farright = far-right vote share (0-1); pop2008 = population 2008.

Plot the change in far-right support (post-2010 minus pre-2010: mean 2013-2018 minus mean 2001-2008, one point per municipality) by population (log scale, labelled in inhabitants); draw a vertical line at the treatment threshold (5,000). Fill the treated municipalities in red and the untreated in blue. Show the average change in treated (red) and untreated (blue) municipalities as horizontal lines, each on its own side of the threshold: red from the left edge to 5,000, blue from 5,000 to the right edge. Run it.
```

## Step 5: open the script in R and examine it

Open `scripts/lab_did.R` in RStudio and read it line by line.

- **Does it do what it is supposed to do?** Is the change computed from the period means (2013-2018 minus 2001-2008), not from two single elections? Is treatment taken from the `treated` variable? Is the population axis labelled in inhabitants, not in logs? Do the two average lines stop at the threshold?
- **Does it run?** Clear the environment and run the whole script yourself (`Ctrl/Cmd+Shift+Enter`). Do not rely on the agent saying that it ran.

Check against known values, without asking the agent: 7,964 municipalities; average change +2.27 points for the treated and +0.73 for the controls. Their difference, 1.54 points, is the published DiD estimate.

## Step 6: interpret

Write one or two sentences each, without asking the agent:

- **Compare your plot with the one we expected.** Is there a clear step at 5,000? Do the municipalities cluster around their group's average, or do they follow a trend in size?
- **What does this do to the identifying assumption?** DiD assumes that, without the reform, treated and control municipalities would have followed parallel trends. Be ready to explain your answer to the class.
