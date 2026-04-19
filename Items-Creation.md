<h1>💎 Items Creation</h1>

<p>With <b>SimpleModLib</b>, creating items is extremely streamlined. In just a few steps, you can define items that are automatically registered in the game and fully equipped with <b>DataGen</b> (models, textures, and translations).</p>

<hr />

<h2>1. The Data Structure</h2>
<p>To register items, you must provide a list of <code>ItemsEntry.ItemData</code> objects to the <code>RegistryData.Builder()</code> using the <code>.setItemsEntries()</code> method.</p>

<p>It is recommended to initialize a list to hold all your item definitions:</p>

<pre><code>
List&lt;ItemsEntry.ItemData&gt; itemData = new ArrayList&lt;&gt;(List.of(
    // Your item data entries will go here
));
</code></pre>

<hr />

<h2>2. Creating a Simple Item</h2>
<p>For a standard 2D item, use the static method <code>ItemsEntry.create()</code>. This handles the ID, the display name, and the texture path in one go.</p>

<pre><code>ItemsEntry.create(String item_id, String item_name, String texture_location)</code></pre>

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
      <td><code>item_id</code></td>
      <td>The unique ID for the item. The Mod ID is added automatically via the Platform.</td>
    </tr>
    <tr>
      <td><code>item_name</code></td>
      <td>The English display name. DataGen will use this to generate lang files.</td>
    </tr>
    <tr>
      <td><code>texture_location</code></td>
      <td>The resource path (e.g., <code>"modid:item/name"</code>) used for the generated JSON model.</td>
    </tr>
  </tbody>
</table>

<p><b>Example:</b></p>
<pre><code>
ItemsEntry.create("diamond_apple", "Diamond Apple", "your_mod_id:item/diamond_apple")
</code></pre>

<hr />

<h2>3. Advanced Item Properties</h2>
<p>If you need more control, the <code>create</code> method supports several chainable modifiers:</p>

<ul>
  <li><code>.setItemRarity(ItemRarity rarity)</code>: Changes the item's color/rarity.</li>
  <li><code>.setCustomClass(CustomItemClass customClass)</code>: Allows using a custom Java class.
    <br><i>Example:</i> <code>.setCustomClass((properties) -> new MyCustomItem((Item.Properties) properties))</code>
  </li>
  <li><code>.setFoodPropriety(FoodPropriety food)</code>: Converts the item into food.</li>
</ul>

<hr />

<h2>🍎 Food Properties (FoodPropriety)</h2>
<p>The <code>FoodPropriety</code> record contains everything the Registry Manager needs to define food behavior:</p>

<pre><code>FoodPropriety(int nutrition, float saturation, boolean isMeat, boolean canEatWhenFull, int eatTicks, Map&lt;Object, Float&gt; effects)</code></pre>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Field</th>
      <th align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>nutrition</code></td>
      <td>Amount of hunger points restored.</td>
    </tr>
    <tr>
      <td><code>saturation</code></td>
      <td>Saturation level provided.</td>
    </tr>
    <tr>
      <td><code>isMeat</code></td>
      <td>Whether it's meat (e.g., for wolf healing).</td>
    </tr>
    <tr>
      <td><code>canEatWhenFull</code></td>
      <td>If true, the player can eat it even with a full hunger bar.</td>
    </tr>
    <tr>
      <td><code>eatTicks</code></td>
      <td>Ticks required to consume (Vanilla default is 32).</td>
    </tr>
    <tr>
      <td><code>effects</code></td>
      <td>A map of effects (e.g., <code>Map&lt;MobEffectInstance, Float&gt;</code>) and their probability (0.0 to 1.0).</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>⚔️ Tools Creation</h2>
<p>Beyond standard items and food, <b>SimpleModLib</b> provides a dedicated system for creating tools (Pickaxes, Swords, Axes, etc.) with custom stats and automatic DataGen support.</p>

<p>To create a tool, use the static method <code>ToolsEntry.create()</code>. This method requires specific parameters to define the tool's behavior and tier.</p>

<pre><code>ToolsEntry.create(String item_id, String item_name, String texture_location, ToolType toolType, SimpleTier tier)</code></pre>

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
      <td><code>toolType</code></td>
      <td>The type of tool being created. Use the <code>ToolsEntry.ToolType</code> enum (e.g., <code>PICKAXE</code>, <code>SWORD</code>, <code>AXE</code>, <code>SHOVEL</code>, <code>HOE</code>).</td>
    </tr>
    <tr>
      <td><code>tier</code></td>
      <td>A <code>SimpleTier</code> record containing the technical stats (durability, speed, etc.) for the tool.</td>
    </tr>
  </tbody>
</table>

<hr />

<h3>🛠️ Defining a Tier (SimpleTier)</h3>
<p>The <code>SimpleTier</code> record allows you to define custom material properties without creating complex vanilla classes. It uses the following parameters:</p>

<pre><code>SimpleTier(int uses, float speed, float attackDamageBonus, int level, int enchantmentValue, String repairIngredientID)</code></pre>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Field</th>
      <th align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>uses</code></td>
      <td>The total durability (number of uses) of the tool.</td>
    </tr>
    <tr>
      <td><code>speed</code></td>
      <td>Mining speed (e.g., how fast a pickaxe breaks blocks).</td>
    </tr>
    <tr>
      <td><code>attackDamageBonus</code></td>
      <td>The base attack damage added to the tool.</td>
    </tr>
    <tr>
      <td><code>level</code></td>
      <td>Harvest level: 0 (Wood/Gold), 1 (Stone), 2 (Iron), 3 (Diamond), 4 (Netherite).</td>
    </tr>
    <tr>
      <td><code>enchantmentValue</code></td>
      <td>The enchantability level (higher means better enchantments at the table).</td>
    </tr>
    <tr>
      <td><code>repairIngredientID</code></td>
      <td>The Registry ID of the item used to repair this tool in an anvil (e.g., <code>"minecraft:stick"</code>).</td>
    </tr>
  </tbody>
</table>

<hr />

<h3>Example: Creating a "Super Stick" Sword</h3>
<p>Here is how to create a custom sword with high damage and Netherite-level harvest capabilities:</p>

<pre><code>
ToolsEntry.create("super_stick", "Super Stick", "minecraft:item/stick", ToolsEntry.ToolType.SWORD,
    new ToolsEntry.SimpleTier(
        100,                  // Durability
        5.0f,                 // Speed
        10.0f,                // Attack Damage Bonus
        4,                    // Harvest Level (Netherite)
        10,                   // Enchantability
        "minecraft:stick"     // Repair Ingredient
    )
)
</code></pre>

<hr />

<p align="center">
  <b>Ready to add blocks?</b><br>
  <a href="Blocks-Creation">Go to Blocks Creation</a>
</p>


