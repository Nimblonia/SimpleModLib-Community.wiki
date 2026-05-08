<h1>🎨 Creative Tabs Creation</h1>

<p><b>SimpleModLib</b> simplifies the process of creating custom Creative Mode Tabs. The library automatically handles the registration and the <b>DataGen</b> necessary to display your tabs and their contents in the game.</p>

<hr />

<h2>1. The Data Structure</h2>
<p>To register custom tabs, you must provide a list of <code>TabsEntry.TabData</code> objects to the <code>RegistryData.Builder()</code> using the <code>.setTabEntries()</code> method.</p>

<p>It is recommended to initialize a list to organize all your custom tabs:</p>

<pre><code>
List&lt;TabsEntry.TabData&gt; tabData = new ArrayList&lt;&gt;(List.of(
    // Your tab data entries will go here
));
</code></pre>

<hr />

<h2>2. Creating a Custom Tab</h2>
<p>To define a new tab, use the static method <code>TabsEntry.create()</code>. This method defines the identity, the name, the icon, and the items that will appear inside the tab.</p>

<pre><code>TabsEntry.create(String tab_id, String tab_name, String item_icon, List&lt;String&gt; items_id)</code></pre>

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
      <td><code>tab_id</code></td>
      <td>The unique ID for the creative tab.</td>
    </tr>
    <tr>
      <td><code>tab_name</code></td>
      <td>The English display name. DataGen will use this for automated translations.</td>
    </tr>
    <tr>
      <td><code>item_icon</code></td>
      <td>The Registry ID of the item to be used as the tab icon (e.g., <code>"minecraft:oak_log"</code>).</td>
    </tr>
    <tr>
      <td><code>items_id</code></td>
      <td>A list of item IDs that will be displayed inside this tab.</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>🚀 Implementation Example</h2>
<p>In this example, we create a custom tab named "My Wood Collection" using an Oak Log as an icon and filling it with various vanilla logs:</p>

<pre><code>
TabsEntry.create("wood_tab", "My Wood Collection", "minecraft:oak_log", 
    List.of(
        "minecraft:oak_log",
        "minecraft:spruce_log",
        "minecraft:dark_oak_log",
        "minecraft:birch_log"
    )
)
</code></pre>


<hr />

<p align="center">
  <b>Done with tabs?</b><br>
  <a href="Registry-Manager">Return to Registry Manager</a> | <a href="Home">Back to Home</a>
</p>