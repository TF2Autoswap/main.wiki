<html><head></head><body><h1>Cosmetic Swaps</h1>
<p>This guide covers swapping cosmetic items — hats, miscs, and other wearable items.</p>
<p>For weapon swaps see <a>Weapon Swaps</a>.</p>
<hr>
<h2>Step by step — interactive mode</h2>
<p>Select <strong>option 1</strong> from the main menu.</p>
<h3>Step 1 — Class</h3>
<p>Choose which class the item belongs to, or select "all (no filter)" to search all classes.</p>
<h3>Step 2 — Item to replace</h3>
<p>Search for the cosmetic you want to replace. This is the slot that will show the new model.</p>
<p>The search is flexible — try the item's name, part of its name, or its internal keyword.</p>
<h3>Step 3 — Replacement source</h3>
<p>Choose where the replacement model comes from:</p>

Option | When to use
-- | --
TF2's built-in cosmetics | Swapping one TF2 item for another
Import a model from disk | Using a custom model downloaded from Gamebanana or elsewhere


<p>You can still proceed past any warning. The choice is yours.</p>
<hr>
<h2>Command line examples</h2>
<p>Basic swap — replace one cosmetic with another:</p>
<pre><code>python3 tf2autoswap.py hollowhead hot_air
</code></pre>
<p>With class filter for all-class items:</p>
<pre><code>python3 tf2autoswap.py cozy_camper cozy_camper --filter pyro
</code></pre>
<p>Import a custom model from disk:</p>
<pre><code>python3 tf2autoswap.py --import ~/Downloads/mymod/models/player/items/pyro/myhat.mdl hot_air
</code></pre>
<p>Preview without building:</p>
<pre><code>python3 tf2autoswap.py hollowhead hot_air --dry-run
</code></pre>
<hr>
<h2>Notes</h2>
<ul>
<li>Only one replacement per cosmetic slot can be active at a time</li>
<li>Re-run the preloader install step after any TF2 update</li>
<li>Changes are client-side only — other players see the original item</li>
</ul></body></html>