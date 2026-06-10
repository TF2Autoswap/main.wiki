<html><head></head><body><h1>Usage Guide</h1>
<p>TF2autoswap has two modes — interactive and command line.</p>
<hr>
<h2>Interactive mode</h2>
<p>Run with no arguments to open the main menu:</p>
<pre><code>python3 tf2autoswap.py
</code></pre>
<p>The menu has four options:</p>

Option | What it does
-- | --
1. Create a cosmetic swap | Guided 5-step flow for swapping cosmetic items
2. Create a weapon swap | Guided 5-step flow for swapping weapon models
3. List / remove mods I've made | Browse and delete built mods
4. List addons in the preloader folder | See what is installed in the preloader


<hr>
<h2>Searching for items</h2>
<p>The tool searches TF2's internal file names (keywords) for items.</p>
<p>Search is flexible:</p>
<ul>
<li>Spaces and underscores both work — searching <code>hot air</code> finds <code>hot_air</code></li>
<li>Punctuation is ignored — <code>crusader's getup</code> finds <code>crusaders_getup</code></li>
<li>If a keyword returns no results, the tool searches item names automatically</li>
<li>If there is only one match, it is selected automatically</li>
<li>Typos get a "did you mean" suggestion</li>
</ul>
<h3>Finding keywords manually</h3>
<p>If you need to find a keyword yourself, use backpack.tf:</p>
<ol>
<li>Go to <code>https://backpack.tf/overview/Item Name</code></li>
<li>Find the line that says <strong>Player model defined as</strong> — the keyword is the file name shown there</li>
</ol>
<hr>
<h2>Risk warning</h2>
<p>On first run the tool shows a risk warning covering VAC bans, competitive league policies, and using the tool while TF2 is closed. Type <code>agree</code> to accept and continue. On subsequent runs a one-line reminder is shown instead.</p>
<p>To reset the acknowledgement (for testing or a fresh install), delete <code>output/.acknowledged</code> from the tool folder.</p>
<hr>
<h2>Dry run</h2>
<p>Use <code>--dry-run</code> to preview a swap without writing any files:</p>
<pre><code>python3 tf2autoswap.py scattergun pistol --weapon --dry-run
</code></pre>
<p>This shows the files that would be built and their sizes, then exits without saving anything. Also available as a preview in interactive mode at the confirm step.</p></body></html>