<h1>🧱⚙️ Block Entities Creation</h1>

<p>Creating <b>Block Entities</b> (formerly known as Tile Entities) with <b>SimpleModLib</b> is highly efficient. The library automatically handles the registration of the Block Entity, the associated Block, its Item, and all necessary <b>DataGen</b> resources in a single step.</p>

<hr />

<h2>1. The Data Structure</h2>
<p>Block Entities are managed using <code>BlockEntitysEntry.BlockEntityData</code> objects. These are passed to the <code>RegistryData.Builder()</code> via the <code>.setBlockEntitysEntries()</code> method.</p>

<p>We recommend using a list to organize your definitions:</p>

<pre><code>
List&lt;BlockEntitysEntry.BlockEntityData&gt; blockEntityData = new ArrayList&lt;&gt;(List.of(
    // Your block entity entries will go here
));
</code></pre>

<hr />

<h2>2. Creating a Block Entity</h2>
<p>To define a new Block Entity, use the static method <code>BlockEntitysEntry.createBlockEntity()</code>. This method links your custom logic with a block definition.</p>

<pre><code>BlockEntitysEntry.createBlockEntity(String id, CustomBlockEntityClass customClass, BlocksEntry.BlockData blockData)</code></pre>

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
      <td><code>blockentity_id</code></td>
      <td>The unique ID for the Block Entity.</td>
    </tr>
    <tr>
      <td><code>customClass</code></td>
      <td>A lambda or reference to your custom class that extends <code>BlockEntity</code>.</td>
    </tr>
    <tr>
      <td><code>blockData</code></td>
      <td>A <code>BlocksEntry.BlockData</code> object. Please refer to the <a href="Blocks-Creation">Blocks Creation</a> guide for details.</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>🚀 Implementation Example</h2>
<p>In this example, we create a "Radio" block entity. Note how we define both the entity logic and the block properties (including a custom block class) in the same block of code:</p>

<pre><code>
BlockEntitysEntry.createBlockEntity("radio",
    // 1. Define the Block Entity constructor
    (type, pos, state) -> new RadioBlockEntity((BlockEntityType&lt;?&gt;) type, (BlockPos) pos, (BlockState) state),
    
    // 2. Define the associated Block data
    BlocksEntry.create("radio", "Radio", "your_modid:block/radio_texture")
        .setCustomClass((p) -> new RadioBlock((BlockBehaviour.Properties) p))
        .setProprieties(BlockBehaviour.Properties.copy(Blocks.OAK_WOOD))
)
</code></pre>

<hr />

<h3>💡 Pro Tip</h3>
<p>By nesting <code>BlocksEntry.create()</code> inside the block entity creation, <b>SimpleModLib</b> ensures that the Block is correctly linked to the Entity. All DataGen for the block (model, blockstate, etc.) will still be generated automatically.</p>

<hr />

<p align="center">
  <b>Next:</b> coming soon...
</p>