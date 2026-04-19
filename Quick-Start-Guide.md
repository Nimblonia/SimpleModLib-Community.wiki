<h1>🚀 Getting Started</h1>

<p>Once you have installed the library (Installation Guide coming soon), the first step to integrate <b>SimpleModLib</b> into your mod is to request a <b>Platform</b> instance.</p>

<hr />

<h2>What is the "Platform"?</h2>
<p>The <b>Platform</b> is a core class provided by the library that contains all the methods, registries, and utilities specifically adapted to the Minecraft version you are developing for. It acts as a bridge between your code and the specific game version, ensuring compatibility.</p>

<h3>1. Creating the Platform</h3>
<p>To create a platform instance, use the <code>VersionPlatform.createPlatform</code> method. This method requires two parameters:</p>
<ul>
    <li><b>Mod ID:</b> The unique identifier of your mod.</li>
    <li><b>Version Enum:</b> The specific platform and version you are using (found in <code>VersionPlatform.MINECRAFT_PLATFORM</code>).</li>
</ul>

<p><i>Example:</i> If you are developing for Forge 1.20.1, you would use: <code>VersionPlatform.MINECRAFT_PLATFORM.FORGE_1_20_1</code>.</p>

<h3>2. Initializing the Platform</h3>
<p>After creating the platform, you must call its initialization method. For Forge, this requires the <b>Mod Event Bus</b> and your <b>Mod ID</b>.</p>
<blockquote>
    <b>Note:</b> It is highly recommended to store the Platform instance in a static variable within your main Mod class for easy access.
</blockquote>

<hr />

<h2>Implementation Example (Forge 1.20.1)</h2>
<p>Here is how your main mod class should look when setting up the library:</p>

<pre><code>
@Mod(MOD.MODID)
public class MOD {
    public static final String MODID = "your_mod_id";
    private static final Logger LOGGER = LogUtils.getLogger();

    // Store the platform instance globally
    public static Forge1_20_1Platform Platform = null;

    public MOD() {
        IEventBus modEventBus = FMLJavaModLoadingContext.get().getModEventBus();

        // 1. Create the platform
        Platform = (Forge1_20_1Platform) VersionPlatform.createPlatform(MODID, VersionPlatform.MINECRAFT_PLATFORM.FORGE_1_20_1);
        
        // 2. Initialize the platform
        Platform.initialization(modEventBus, MODID);
    }
}
</code></pre>

<hr />

<p align="center">
  <b>Next:</b> <a href="https://github.com/Nimblonia/SimpleModLib-Community/wiki/Registry-Manager">Learn how to use Registry Manager.</a>
</p>