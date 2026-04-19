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

<p align="center">
  <b>Ready to add blocks?</b><br>
  <a href="Blocks-Creation">Go to Blocks Creation</a>
</p>