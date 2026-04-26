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
<p>You can define drops directly in the block declaration. These will be generated as <b>Loot Table JSONs</b> automatically.</p>

<pre><code>
BlocksEntry.create("bauxite_ore", "Bauxite Ore", "your_modid:block/bauxite_ore")
            .addBlockDrop("your_mod_id:raw_bauxite", 1, 3, 1.0f) // 100% chance to drop 1-3
            .addBlockDrop("minecraft:diamond", 1, 2, 0.2f)      // 20% chance to drop 1-2
</code></pre>

<hr />

<h2>⛏️ Mining Settings (BlockMineableSettings)</h2>
<p>The <code>BlockMineableSettings</code> record tells the DataGen which tool is needed to break the block and drop its items.</p>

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
      <td>Enum <code>BlockMineableSettings.ToolType</code> (e.g., <code>PICKAXE</code>, <code>AXE</code>, <code>SHOVEL</code>).</td>
    </tr>
    <tr>
      <td><code>toolQuality</code></td>
      <td>Enum <code>BlockMineableSettings.ToolQuality</code> (e.g., <code>STONE</code>, <code>IRON</code>, <code>DIAMOND</code>).</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>🎨 Custom States (CustomState)</h2>
<p>The <code>CustomState</code> record allows the Registry Manager to generate the <b>blockstates JSON</b>, assigning different models or rotations based on block properties.</p>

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
      <td>A map of block property conditions. Key: property name (e.g., <code>"axis"</code>), Value: value (e.g., <code>"x"</code>).</td>
    </tr>
    <tr>
      <td><code>modelLocation</code></td>
      <td>Path to the JSON model resource in your assets.</td>
    </tr>
    <tr>
      <td><code>rotationX / rotationY</code></td>
      <td>Model rotation on the X/Y axis (Valid values: 0, 90, 180, 270).</td>
    </tr>
  </tbody>
</table>

<hr />

<p align="center">
  <b>Ready to add Block Entities?</b><br><a href="https://github.com/Nimblonia/SimpleModLib-Community/wiki/Blocks-Entities-Creation">Go to Block Entities Creation</a>
</p>