<html><head></head><body><h1>Weapon Swaps</h1>
<p>This guide covers swapping weapon models — both the viewmodel (first person) and worldmodel (third person) are swapped in one operation.</p>
<p>For cosmetic swaps see <a>Cosmetic Swaps</a>.</p>
<hr>
<h2>How weapon swaps work</h2>
<p>TF2 weapons have two separate model files:</p>

Model type | What it is | Path in VPK
-- | -- | --
Viewmodel | What you see in first person | models/weapons/c_models/
Worldmodel | What other players see | models/weapons/w_models/


<p>You can still proceed past the warning. The choice is yours.</p>
<hr>
<h2>Command line examples</h2>
<p>Basic weapon swap:</p>
<pre><code>python3 tf2autoswap.py scattergun pistol --weapon
</code></pre>
<p>Preview without building:</p>
<pre><code>python3 tf2autoswap.py scattergun pistol --weapon --dry-run
</code></pre>
<p>Search for weapons without building:</p>
<pre><code>python3 tf2autoswap.py scattergun --list --weapon
</code></pre>
<hr>
<h2>Notes</h2>
<ul>
<li>Melee weapons typically do not have separate worldmodels — viewmodel only is expected behaviour, not an error</li>
<li>Only one replacement per weapon slot can be active at a time</li>
<li>Re-run the preloader install after any TF2 update</li>
<li>Changes are client-side only — other players see the original weapon</li>
</ul></body></html>