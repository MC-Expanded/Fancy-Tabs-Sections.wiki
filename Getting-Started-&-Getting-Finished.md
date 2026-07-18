Fancy Tab Sections enables developers to make Sections for their Creative Mode Tabs. The library is designed to be Jar-in-Jar'd, meaning no extra downloads are needed for the end user.

![image](https://github.com/user-attachments/assets/813d8973-8f6e-4a66-84a0-58fa7a83a960)

# Gradle Setup

To get started add modrinth's maven to your repositories like such:

```
repositories
{
    //modrinth
    maven {
        url = "https://api.modrinth.com/maven"
    }    
}
```

You can then add Fancy Tab Sections to your dependencies like such:

```
dependencies {
    //fancy tab sections
    jarJar(implementation("maven.modrinth:fancytabsections:6.0-NEOFORGE-1.21.1"))
}
```

`6.0-NEOFORGE-1.21.1` should be the latest version which can be found on the modrinth/curseforge page.

You can now start using the library.

> [!CAUTION] 
> **DO NOT ADD A VERSION RANGE TO YOUR `neoforge.mods.toml`**!!
>
> Backwards-compatible Jar-in-Jar libraries such as FTS should not have a version range in your mods.toml
> 
> Doing so will prevent other mods from loading newer versions, possibly causing crashes!
>
> FTS does not need to be defined in your mods.toml as it's always included regardless.

# Registering Sections

To register a section simply call [FancyTabSections#addSection](https://github.com/MC-Expanded/Fancy-Tabs-Sections/blob/1.21.1/src/main/java/net/mcexpanded/fancytabsections/FancyTabSections.java#L34-L37) inside your mod's constructor, providing a `Section`.

![image](https://github.com/user-attachments/assets/cccee0b8-1e70-43bf-b5fb-cdd9ccef0ae2)

Fancy Tab Sections provides an example class with several implementation examples which can be [found here](https://github.com/MC-Expanded/Fancy-Tabs-Neo/blob/1.21.1-NEOFORGE/src/main/java/net/mcexpanded/fancytabsections/FTSExampleMod.java).

There are 2 built-in ready-to-use classes which implement section. `SectionTextured` and `SectionColored`.

Here is an example of an implementation

```
//this adds a solid coloured section to the CreativeModeTab registered under the ID "fancytabsections:dirty_tools"
        FancyTabSections.addSection(rl("dirty_tools"),
                //identifier of the section
                new SectionColored(rl("very_dirty_tools"))
                        //title to display in the "empty row" (banner) of the section
                        //by default the title will use the translation key `section.[namespace].[path]`, just as shown here
                        .setTitle(Component.translatable("section.fancytabsections.very_dirty_tools"))
                        //background color of the "empty row" - ARGB
                        .setBannerColor(0xFF1a1a2e)
                        //text color - ARGB
                        .setTextColor(0xFFBBAA66)
                        //text shadow
                        .setTextShadow(true)

                        //adds an item
                        .add(Items.BRUSH)
                        //adds a modded item, using the DeferredItem<Item>
                        .add(FTSExampleModItems.MISSINGNO)
                        //adds an ItemStack
                        .add(() ->
                        {
                            ItemStack exampleItemStack = Items.STONE_AXE.getDefaultInstance();
                            exampleItemStack.setDamageValue(20);
                            return exampleItemStack;
                        })
                        //adds a registry dependent item
                        .add((registry) ->
                        {
                            //in this example we use the registry to access the minecraft:pickaxes tag, and all items from it!
                            return registry.lookup(Registries.ITEM)
                                    .map(lookup -> lookup.get(ItemTags.PICKAXES)
                                            .map(named -> named.stream()
                                                    .map(holder -> holder.value().getDefaultInstance()).toList()
                                            ).orElse(List.of()))
                                    .orElseGet(List::of);
                        })
        );
```

You may also look at [Starcatcher which implements this library](https://github.com/wdiscute/starcatcher/blob/v3-1.21.1/src/main/java/com/wdiscute/starcatcher/registry/SCCreativeModeTabs.java).

Please note that Fancy Tab Sections does not register a Creative Mode Tab for you. You can either register your tab as usual, or use FTS's helper
```
//register creative mode tab
FancyTabSections.registerCreativeModeTab(modEventBus, rl("fancy_things"), Items.DIAMOND);
```

# Making your own custom Section behaviour

Fancy Tab Sections accepts any class which implements `Section`. This means you can make your own Section behaviour very easily. If you want to do this I would hope you know enough about java that any further explanation is not needed. 