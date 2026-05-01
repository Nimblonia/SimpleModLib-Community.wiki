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

<h2>2. Block Creation Methods</h2>

<h3>Standard Cube (Single Texture)</h3>
<p>For a standard cube with the same texture on all six sides, use <code>BlocksEntry.create()</code>.</p>
<pre><code>BlocksEntry.create(String block_id, String block_name, String texture_location)</code></pre>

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

<br>

<h3>Multi-Face Block (Unique Textures)</h3>
<p>If you need a block where each face has a different texture, use <code>BlocksEntry.createMultiFace()</code>.</p>
<pre><code>BlocksEntry.createMultiFace(String block_id,String block_name, String north_texture, String east_texture, String south_texture, String west_texture, String top_texture, String bottom_texture)</code></pre>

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
      <td><code>north_texture, east_texture, south_texture, west_texture</code></td>
      <td>Textures for the side faces of the block.</td>
    </tr>
    <tr>
      <td><code>top_texture, bottom_texture</code></td>
      <td>Textures for the top and bottom faces.</td>
    </tr>
  </tbody>
</table>

<p><b>Example:</b></p>
<pre><code>
BlocksEntry.createMultiFace("multi_color", "Multi Color Block", 
    "minecraft:block/yellow_wool", "minecraft:block/brown_wool", 
    "minecraft:block/purple_wool", "minecraft:block/red_wool", 
    "minecraft:block/lime_wool", "minecraft:block/blue_wool")
</code></pre>

<hr />

<h2>3. Advanced Block Properties</h2>
<p>Both creation methods support chainable modifiers to define complex behaviors:</p>

<ul>
  <li><code>.setProprieties(Object properties)</code>: Set vanilla block properties (hardness, resistance, etc.).</li>
  <li><code>.setBlockMineableSettings(BlockMineableSettings settings)</code>: Define tool requirements.</li>
  <li><code>.setCustomClass(CustomBlockClass customClass)</code>: Use a custom Java class.
    <br><i>Example:</i> <code>.setCustomClass((properties) -> new MyCustomBlock((BlockBehaviour.Properties) properties))</code>
  </li>
  <li><code>.addCustomState(CustomState customState)</code>: Add dynamic textures based on blockstates.</li>
</ul>

<hr />

<h2>💎 Custom Loot Tables (Block Drops)</h2>
<p>Define drops directly in the declaration. These are automatically generated as Loot Table JSONs.</p>

<pre><code>
BlocksEntry.create("bauxite_ore", "Bauxite Ore", "your_modid:block/bauxite_ore")
            .addBlockDrop("your_mod_id:raw_bauxite", 1, 3, 1.0f) // 100% chance to drop 1-3
            .addBlockDrop("minecraft:diamond", 1, 2, 0.2f)      // 20% chance to drop 1-2
</code></pre>

<hr />

<h2>⛏️ Mining Settings (BlockMineableSettings)</h2>
<p>Tells DataGen which tool and quality level are required to mine the block.</p>
<pre><code>BlockMineableSettings(ToolType toolType, ToolQuality toolQuality)</code></pre>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Parameter</th>
      <th align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>toolType</code></td>
      <td>Enum <code>BlockMineableSettings.ToolType</code> (PICKAXE, AXE, etc.).</td>
    </tr>
    <tr>
      <td><code>toolQuality</code></td>
      <td>Enum <code>BlockMineableSettings.ToolQuality</code> (STONE, IRON, DIAMOND, etc.).</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>🎨 Custom States (CustomState)</h2>
<p>Generates the <b>blockstates JSON</b> to assign models and rotations based on properties.</p>
<pre><code>CustomState(Map&lt;String, String&gt; conditions, String modelLocation, int rotationX, int rotationY)</code></pre>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Parameter</th>
      <th align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>conditions</code></td>
      <td>Map of properties (e.g., <code>"axis" : "x"</code>).</td>
    </tr>
    <tr>
      <td><code>modelLocation</code></td>
      <td>Resource path to the JSON model.</td>
    </tr>
    <tr>
      <td><code>rotationX / rotationY</code></td>
      <td>Model rotation (0, 90, 180, 270).</td>
    </tr>
  </tbody>
</table>

<hr />

<p align="center">
  <b>Ready to add Block Entities?</b><br>
  <a href="https://github.com/Nimblonia/SimpleModLib-Community/wiki/Blocks-Entities-Creation">Go to Block Entities Creation</a>
</p>