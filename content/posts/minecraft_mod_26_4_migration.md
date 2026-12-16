---
title: 自作 MOD の Minecraft 26.4 移行
created_at: 2026-12-16
tags:
- Minecraft
- Kotlin
- Java
---
どうもこんばんわ。一か月くらいあいてしまった。  
一応ねんのためテストプレイをしているわけですが

![diamond_ore](https://oekakityou.negitoro.dev/original/1441d8cc-56c6-4503-ae98-b589c045095a.png)

ダイヤモンドってめっちゃ固まるようになった？高々4つくらいじゃないの？  
`F3`の文字が小さいのは`4K モニター`なのに初期状態のウィンドウサイズでやってるから説？

壊れたポータル見つけた、`修繕`付きスコップありました。ガチでどうでもいいところで運使い果たした？？？

![修繕付きスコップ](https://oekakityou.negitoro.dev/original/1061cec6-7849-4629-854f-a8f99cf8dab1.png)

# 本題
`26.4`が公開されたので更新しました。地味にめんどい！

# 差分
- https://github.com/takusan23/ClickManaita2/compare/26.3-fabric...26.4-fabric
- https://github.com/takusan23/ClickManaita2/compare/26.3-neoforge...26.4-neoforge
- https://github.com/takusan23/ClickManaita2/compare/26.3-forge...26.4-forge

# ドキュメント
いつもどおり`Fabric`から出てます！！

https://fabricmc.net/2026/12/08/264.html

## Gradle
- Fabric
    - `9.8.2`
- NeoForge
    - `9.2.1`
- Forge
    - `9.7.1`

## SoundType が BlockSoundSets に変更になった

```kotlin
/** 木製。2個増える */
val CLICKMANAITA_WOOD_BLOCK = ClickManaitaBaseBlock(BlockBehaviour.Properties.of().mapColor(MapColor.WOOD).instrument(NoteBlockInstrument.BASS).strength(2.5F).sound(SoundType.WOOD).ignitedByLava().setId(KEY_CLICKMANAITA_WOOD_BLOCK), 2)
```

`SoundType`が消えた赤く表示されている。  
調べた感じ`BlockSoundSets`に名前が変わってたらしい。ので`SoundType.WOOD`を`BlockSoundSets.WOOD`に書き換えました。

```kotlin
/** 木製。2個増える */
val CLICKMANAITA_WOOD_BLOCK = ClickManaitaBaseBlock(BlockBehaviour.Properties.of().mapColor(MapColor.WOOD).instrument(NoteBlockInstrument.BASS).strength(2.5F).sound(BlockSoundSets.WOOD).ignitedByLava().setId(KEY_CLICKMANAITA_WOOD_BLOCK), 2)
```

## Slot クラスの引数が増えてる
`Slot`クラスに`Slot.Selection`の`enum`を取る引数が増えました。何に使ってるのかは分かりませんが用途を入れる必要があるので、まあなんかアクセシビリティ的な使われ方をするんじゃないかな。  
（読み上げ機能？でどこから読み上げるか的な？）

```kotlin
addSlot(Slot(inventory, j + i * 3, 30 + j * 18, 17 + i * 18, Slot.Section.RESULT))
```

プレイヤーの`インベントリ`や`ホットバー`なんかも`enum`にあるのでそれを指定すればよさそう？

```kotlin
// インベントリのGUIを開く
inventory.startOpen(playerInventory.player)

// 完成品スロット
addSlot(Slot(inventory, 9, 124, 35, Slot.Section.INPUT))

// リセットテーブルの 3x3 のスロット
repeat(3) { i ->
    repeat(3) { j ->
        addSlot(Slot(inventory, j + i * 3, 30 + j * 18, 17 + i * 18, Slot.Section.RESULT))
    }
}
// プレイヤーのインベントリ
repeat(3) { m ->
    repeat(9) { l ->
        addSlot(Slot(playerInventory, l + m * 9 + 9, 8 + l * 18, 84 + m * 18, Slot.Section.INVENTORY))
    }
}
// プレイヤーのホットバー
repeat(9) { m ->
    addSlot(Slot(playerInventory, m, 8 + m * 18, 142, Slot.Section.HOTBAR))
}
```

## GUI 描画周り
この辺いつも変わってる気がしなくもない

```kotlin
// いままで
override fun extractBackground(graphics: GuiGraphicsExtractor, mouseX: Int, mouseY: Int, a: Float) {
    super.extractBackground(graphics, mouseX, mouseY, a)
    val x = (width - imageWidth) / 2
    val y = (height - imageHeight) / 2
    graphics.blit(RenderPipelines.GUI_TEXTURED, TEXTURE, x, y, 0f, 0f, imageWidth, imageHeight, 256, 256)
}

// なおした
override fun extractBackground(graphics: GuiGraphicsExtractor) {
    super.extractBackground(graphics)
    val x = (width - imageWidth) / 2
    val y = (height - imageHeight) / 2
    graphics.blit(GuiPipeline.TEXTURED, TEXTURE, x, y, 0f, 0f, imageWidth, imageHeight, 256, 256)
}
```

```kotlin
// いままで
override fun extractLabels(graphics: GuiGraphicsExtractor, xm: Int, ym: Int) {
    super.extractLabels(graphics, xm, ym)
    // アイテムが戻せない場合はなんで戻せないのか理由を
    val verify = resetTableScreenHandler.recipeVerifyResult
    // エラー時は利用できない理由を
    val textColorPair = ResetTableTool.resolveUserDescription(verify) ?: return
    // テキスト描画
    graphics.text(
        font,
        textColorPair.first,
        ((RESET_SLOT_POS_X + (SLOT_WIDTH / 2f)) - (font.width(textColorPair.first) / 2)).toInt(), // 真ん中にするため
        60,
        textColorPair.second,
        false
    )
}

// なおした（引数ではなく関数の中身が変わってるのはわたしのせい）
override fun extractLabels(graphics: GuiGraphicsExtractor) {
    super.extractLabels(graphics)
    // アイテムが戻せない場合はなんで戻せないのか理由を
    val result = resetTableScreenMenu.recipeVerifyResult ?: return
    // テキスト描画
    graphics.text(
        font,
        result.getLocalizeText(),
        ((RESET_SLOT_POS_X + (SLOT_WIDTH / 2f)) - (font.width(result.getLocalizeText()) / 2)).toInt(), // 真ん中にするため
        60,
        result.textColor,
        false
    )
}
```

## GUI 登録周り
ここは結構変わった気がする。参考になるかわからんけど（`Kotlin`で書いたから余計に）一応残します。

コードを見るなら↓  
https://github.com/takusan23/ResetTable/commit/22fc34f494aabe3eb60ed4c9e0a61f25b6d00f53

すでに`GUI`を実装したことがある場合は、`なんとかかんとかScreen`クラス（`AbstractContainerScreen`を継承しているはず？）  
と  
`なんとかかんとかMenu`クラス（`AbstractContainerMenu`を継承している？）があるハズで。

```kotlin
class ResetTableScreen(
    private val resetTableScreenMenu: ResetTableScreenMenu,
    inventory: Inventory,
    title: Component
) : AbstractContainerScreen<ResetTableScreenMenu>(resetTableScreenMenu, inventory, title) {

    override fun extractBackground(graphics: GuiGraphicsExtractor) {
        // 以下省略
    }

    // ry
}
```

```kotlin
class ResetTableScreenMenu(
    syncId: Int,
    private val playerInventory: Inventory,
    private val inventory: Container = SimpleContainer(10)
) : AbstractContainerMenu(ResetTableScreenMenus.RESET_TABLE_SCREEN_MENU, syncId) {

    override fun quickMoveStack(player: Player, i: Int): ItemStack {
        // 以下略
    }

    // ry
}
```

この辺の`ExtendedMenuType`とかは変わってなさそうです、が

```kotlin
private val PACKET_CODEC = StreamCodec.ofMember<RegistryFriendlyByteBuf, ResetTableScreenHandlerServerClientData>(
    /* encoder = */ { data, buf -> ResetTableScreenHandlerServerClientData.write(data, buf) },
    /* decoder = */ { buf -> ResetTableScreenHandlerServerClientData.read(buf) }
)

/** リセットテーブルの Menu */
val RESET_TABLE_SCREEN_MENU: ExtendedMenuType<ResetTableScreenMenu, ResetTableScreenHandlerServerClientData> = ExtendedMenuType(
    { syncId, inventory, serverClientData -> ResetTableScreenMenu(syncId, inventory, serverClientData) },
    PACKET_CODEC
)
```

クライアント側で動く`Java (今回は Kotlin)`コードの方で、スクリーンを登録してる箇所が変わってました。  
よく分からないんですけど`BuiltInClientRegistries.MENU_SCREEN`じゃだめで、`WritableRegistry<MenuScreens.ScreenConstructor<*, *>>`でキャストする必要があります。  
これマジかよ、本当かな

```kotlin
// いままで
Registry.register(BuiltInRegistries.MENU, Identifier.fromNamespaceAndPath("resettable", "reset_table_block"), ResetTableScreenMenus.RESET_TABLE_SCREEN_MENU)
MenuScreens.register(ResetTableScreenHandlers.RESET_TABLE_SCREEN_MENU) { handler, inventory, title ->
    ResetTableScreen(handler, inventory, title)
}

// こうやって修正する?
Registry.register(BuiltInRegistries.MENU, Identifier.fromNamespaceAndPath("resettable", "reset_table_block"), ResetTableScreenMenus.RESET_TABLE_SCREEN_MENU)
MenuScreens.register(
    BuiltInClientRegistries.MENU_SCREEN as WritableRegistry<MenuScreens.ScreenConstructor<*, *>>,
    ResetTableScreenMenus.RESET_TABLE_SCREEN_MENU,
    MenuScreens.ScreenConstructor<ResetTableScreenMenu, ResetTableScreen> { menu, inventory, title -> ResetTableScreen(menu, inventory, title) }
)
```

`Java`の場合はキャストの部分（`<*>`じゃなく`<?>`だったと思う）と第三引数のラムダの書き方が変わるハズ。

# MOD ローダー別

## Fabric で書いたコードが全部エラーになる
`IDEA`でも`Android Studio`でもなるときある。あるある。1回閉じてソースコードにある`.idea`フォルダを消してもう一回開いてみると大体直ってる。  
消すと`Gradle Sync`をやり直す必要があるかも。（ツールバーの`View > Tool Windows > Gradle`で開いた画面にある、明らかに更新ボタンっぽいのを押す）

![minecraft_mod_package_resolve_error](https://oekakityou.negitoro.dev/original/16e73b5b-91a4-4252-bd6d-6bdabfecd4e0.png)

## Forge のイベント登録を新しい方法に書き換えた
ドキュメントがあります！

https://gist.github.com/PaintNinja/ad82c224aecee25efac1ea3e2cf19b91

`MinecraftForge.EVENT_BUS.register( ここにクラス() )`の書き方が変わってたらしい。打消し線になってた。  
複雑なことをやってない場合は`BusGroup.DEFAULT.register(MethodHandles.lookup(), ここにクラス() )`に書き直せばいいはず。

```java
// これを
MinecraftForge.EVENT_BUS.register(new ClickManaitaPlayerEvent());
// こう
BusGroup.DEFAULT.register(MethodHandles.lookup(), new ClickManaitaPlayerEvent())
```

イベントを受け取るクラスはぱっと見何もしなくてもそのまま動いてそうだった。`@SubscribeEvent`アノテーションをつけるあれ！

```java
public class ClickManaitaPlayerEvent {

    /**
     * ツールチップを出すメソッドが非推奨になってしまったので
     */
    @SuppressWarnings("unused")
    @SubscribeEvent
    public void onItemTooltip(ItemTooltipEvent event) {
        ItemStack itemStack = event.getItemStack();
        List<Component> toolTip = event.getToolTip();

        MutableComponent text = switch (itemStack.getItem()) {
            case ClickManaitaBaseItem baseItem -> baseItem.getHoverText(itemStack);
            case ClickManaitaBlockItem blockItem -> blockItem.getHoverText();
            default -> null;
        };
        if (text != null) {
            toolTip.add(text);
        }
    }

    // ry
}
```

以上です！！！おつ！！！