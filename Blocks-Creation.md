<h1>🧱 Blocks Creation</h1>

<p>Creating blocks with <b>SimpleModLib</b> is designed to be a fast and automated process. The library handles block registration and automatically generates the necessary <b>DataGen</b> resources (models, blockstates, and translations) with minimal code.</p>

<hr />

<h2>1. The Data Structure</h2>
<p>Similar to items, blocks are managed through a list of <code>BlocksEntry.BlockData</code> objects, which are then passed to the <code>RegistryData.Builder()</code> using the <code>.setBlockEntries()</code> method.</p>

<pre><code>
List&lt;BlocksEntry.BlockData&gt; blockData = new ArrayList&lt;&gt;(List.of(
    // Your block data entries will go here
));
</code></pre>

<hr />

<h2>2. Creating a Simple Block</h2>
<p>For a standard cube with a single texture on all sides, use the static method <code>BlocksEntry.create()</code>.</p>

<pre><code>BlocksEntry.create(String block_id, String block_name, String texture_location)</code></pre>

<h3>Parameters Description:</h3>
<table width="100%">
  <thead>
    <tr>
      <th align="left">Parameter</th>
      <th align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>block_id</code></td>
      <td>The unique ID for the block. The Mod ID is added automatically.</td>
    </tr>
    <tr>
      <td><code>block_name</code></td>
      <td>The English display name for lang file generation.</td>
    </tr>
    <tr>
      <td><code>texture_location</code></td>
      <td>The resource path (e.g., <code>"modid:block/name"</code>) for the block model.</td>
    </tr>
  </tbody>
</table>

<p><b>Example:</b></p>
<pre><code>BlocksEntry.create("bauxite_ore", "Bauxite Ore", "your_modid:block/bauxite_ore")</code></pre>

<hr />

<h2>3. Advanced Block Properties</h2>
<p>The <code>create()</code> method supports several chainable modifiers to define complex behaviors and DataGen settings:</p>

<ul>
  <li><code>.setProprieties(Object properties)</code>: Set vanilla block properties (hardness, resistance, etc.).</li>
  <li><code>.setBlockMineableSettings(BlockMineableSettings settings)</code>: Define which tools are required to mine the block.</li>
  <li><code>.setCustomClass(CustomBlockClass customClass)</code>: Use a custom Java class for the block.
    <br><i>Example:</i> <code>.setCustomClass((properties) -> new MyCustomBlock((BlockBehaviour.Properties) properties))</code>
  </li>
  <li><code>.addCustomState(CustomState customState)</code>: Add blockstates for dynamic textures based on conditions.</li>
</ul>

<hr />

<h2>💎 Custom Loot Tables (Block Drops)</h2>
<p>One of the most powerful features is the ability to define drops directly in the block declaration. These will be generated as <b>Loot Table JSONs</b> automatically.</p>

<h3>Methods:</h3>
<ul>
  <li><code>.addBlockDrop(String item_id, int min, int max, float chance)</code>: Basic drop.</li>
  <li><code>.addBlockDrop(String item_id, int min, int max, float chance, List&lt;Object&gt; conditions)</code>: Conditional drop.</li>
</ul>

<h3>Example: Multiple Drops</h3>
<p>In this example, we create an ore that always drops its raw material and has a 20% chance to drop a diamond:</p>

<pre><code>
BlocksEntry.create("bauxite_ore", "Bauxite Ore", "your_modid:block/minerals/bauxite/bauxite_ore")
            .addBlockDrop("your_mod_id:raw_bauxite", 1, 3, 1.0f) // 100% chance to drop 1-3
            .addBlockDrop("minecraft:diamond", 1, 2, 0.2f)      // 20% chance to drop 1-2
</code></pre>

<hr />