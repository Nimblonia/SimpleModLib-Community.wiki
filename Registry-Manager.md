<h1>🛠️ Registry Manager</h1>

<p>The <b>Registry Manager</b> is the heart of <b>SimpleModLib</b>. It allows you to dynamically create content, such as items, blocks, entities, and their DataGen, using a unified system that handles both game registration and resource generation simultaneously.</p>

<hr />

<h2>📋 How it Works</h2>
<p>To register content, you collect all your definitions into a single object called <code>RRegistryData</code>. This record acts as a container that the Registry Manager reads to understand what needs to be added to the game.</p>

<h3>1. Obtaining the Registry Manager</h3>
<p>You can access the manager directly from your initialized Platform instance:</p>
<pre><code>RegistryManager manager = Platform.getRegistryManager();</code></pre>

<h3>2. Using the RegistryData Builder</h3>
<p>Instead of manually creating the record, use the <code>RegistryData.Builder()</code> to assemble your mod's data. Here are the main methods available:</p>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Method</th>
      <th align="left">Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>.setItemsEntries(...)</code></td>
      <td>Register all Item content (standard items, food, etc.).</td>
    </tr>
    <tr>
      <td><code>.setBlockEntries(...)</code></td>
      <td>Register all Block content and their properties.</td>
    </tr>
    <tr>
      <td><code>.setBlockEntitysEntries(...)</code></td>
      <td>Register Block Entities (Tile Entities).</td>
    </tr>
    <tr>
      <td><code>.setEntityEntries(...)</code></td>
      <td>Register Entities (mobs, projectiles, or vehicles).</td>
    </tr>
    <tr>
      <td><code>.setMenuEntries(...)</code></td>
      <td>Register Menus (Container Types for GUIs).</td>
    </tr>
    <tr>
      <td><code>.setDropSettingEntries(...)</code></td>
      <td>Define custom loot tables and block drops.</td>
    </tr>
    <tr>
      <td><code>.setModifierDropSettingEntries(...)</code></td>
      <td>Register Global Loot Modifiers (ModifierDropSettings).</td>
    </tr>
    <tr>
      <td><code>.setRecipeEntries(...)</code></td>
      <td>Add crafting, smelting, or custom recipe types.</td>
    </tr>
    <tr>
      <td><code>.setCustomRecipeSerializers(...)</code></td>
      <td>Register custom serializers for unique recipe types.</td>
    </tr>
    <tr>
      <td><code>.setTranslationEntries(...)</code></td>
      <td>Add automated language translations (Key-Value map).</td>
    </tr>
    <tr>
      <td><code>.setWorldModifierDatas(...)</code></td>
      <td>Handle World Generation (Ores, features, and modifiers).</td>
    </tr>
    <tr>
      <td><code>.setTabEntries(...)</code></td>
      <td>Register all Tabs content.</td>
    </tr>
  </tbody>
</table>

<p><i>Note: All methods require a List or Map of the specific data types provided by the library.</i></p>

<hr />

<h2>🚀 Implementation Example</h2>

<p>You should set up your data in your main class and then use it for both <b>Initialization</b> and <b>Data Generation</b>.</p>

<h3>Main Mod Class</h3>
<pre><code>
@Mod(MOD.MODID)
public class MOD {
    public static final String MODID = "your_mod_id";
    public static Forge1_20_1Platform Platform = null;

    public MOD() {
        IEventBus modEventBus = FMLJavaModLoadingContext.get().getModEventBus();
        Platform = (Forge1_20_1Platform) VersionPlatform.createPlatform(MODID, VersionPlatform.MINECRAFT_PLATFORM.FORGE_1_20_1);
        Platform.initialization(modEventBus, MODID);

        setupMODDataWithSML();
    }

    public static void setupMODDataWithSML() {
        // Build your data container
        RRegistryData registryData = RegistryData.Builder()
                // .setItemsEntries(...) add your data here
                .build();

        // 1. Populate Game Registries (Items, Blocks, etc.)
        Platform.getRegistryManager().populateRegistries(registryData);

        // 2. Store for DataGen
        DataGeneration.registryData = registryData;
    }
}
</code></pre>

<h3>Data Generation Class</h3>
<p>This class handles the automatic creation of JSON files (models, blockstates, etc.).</p>
<pre><code>
@Mod.EventBusSubscriber(modid = MOD.MODID, bus = Mod.EventBusSubscriber.Bus.MOD)
public class DataGeneration {

    public static RRegistryData registryData = null;

    @SubscribeEvent
    public static void gatherData(GatherDataEvent event) {
        if (registryData != null) {
            // Generate all resources automatically based on registryData
            MOD.Platform.getRegistryManager().generateResources(event, registryData);
        }
    }
}
</code></pre>

<hr />

<p align="center">
  <b>Next Steps:</b><br>
  <a href="https://github.com/Nimblonia/SimpleModLib-Community/wiki/Items-Creation">Creating Items</a> | 
  <a href="link-page-blocks">Creating Blocks</a> | 
  <a href="link-page-drops">Handling Drops</a>
</p>