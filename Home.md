# Simple UI

Simple UI provides an additional abstraction on top of "SH1106Wire" protocol by providing higher level menu objects that deals automatically with rendering, positioning and state management.

![alt text](assets/simpleui-overview.png)

* `Container` an object that hosts pages and navigation bar. It is responsible for managing menu context, states and entry point for handling events.
* A `Page` is a screen in the menu system. It can be a simple page with a title and content, or a list page with multiple items. Or any custom page that you can design yourself by extending the `Page` class.
* `Navbar` consists of icons that are automatically generated based on the pages added to the container. You don't deal or create Navbar directly.
* `Item` is "content" of a page. Usually an item require a callback to respond to events.

Additionally Container also provides:
* Screen timeout functionality.
* Rotary encoder debouncing algorithm.

---
**TOC:**

- [Simple UI](#simple-ui)
  - [Functions](#functions)
    - [Container](#container)
      - [Container::Singleton](#containersingleton)
      - [Container::initDisplay](#containerinitdisplay)
      - [Container::addPage](#containeraddpage)
      - [Container::setCurrentPage](#containersetcurrentpage)
      - [Container::onEvent](#containeronevent)
      - [Container::enableScreenSaver](#containerenablescreensaver)
      - [Container::disableScreenSaver](#containerdisablescreensaver)
      - [Container::start](#containerstart)
      - [Container::flipDisplay](#containerflipdisplay)
    - [Page](#page)
      - [Page::Constructor](#pageconstructor)
      - [Page::enable](#pageenable)
      - [Page::enabled](#pageenabled)
      - [Page::enableSaveActions](#pageenablesaveactions)
      - [Page::disableSaveActions](#pagedisablesaveactions)
      - [Page::getIcon](#pagegeticon)
    - [HeroPage](#heropage)
      - [HeroPage::Constructor](#heropageconstructor)
      - [HeroPage::addItem](#heropageadditem)
    - [ListPage](#listpage)
      - [ListPage::Constructor](#listpageconstructor)
      - [ListPage::addItem](#listpageadditem)
    - [Item](#item)
      - [Item::Constructor](#itemconstructor)
      - [Item::onValueChange](#itemonvaluechange)
      - [Item::isEnabled](#itemisenabled)
      - [Item::setEnabled](#itemsetenabled)
    - [PageItem](#pageitem)
      - [PageItem::Constructor](#pageitemconstructor)
    - [HeroPageItem](#heropageitem)
      - [HeroPageItem::Constructor](#heropageitemconstructor)
---

## Functions

### Container

#### Container::Singleton

Provides a singleton instance of the Container.
```cpp
static Container &getInstance(SH1106Wire &display)
```

* `display` SH1106Wire display object that the container will use to render the menu system.

>[!NOTE]
> You handle the pins interrupts and debouncing yourself and pass the onEvent() to the container.

```cpp
static Container &getInstance(SH1106Wire &display, u_int8_t tra, u_int8_t trb, u_int8_t psh);
```

* `display` SH1106Wire display object that the container will use to render the menu system.
* `tra` GPIO pin number for rotary encoder A signal.
* `trb` GPIO pin number for rotary encoder B signal.
* `psh` GPIO pin number for rotary encoder push button signal.

> [!NOTE]
> * The rotary encoder A, B and Push pins are assumed to be pulled up.
> * This constructor will set up the GPIO interrupts and handle the rotary encoder events for you. It also debounces the [rotary encoder](Rotary-debouncing.md) and [push button](Switch-debouncing.md) signal.
> * You still have to assign `pinMode()` manually in your `setup()`.

#### Container::initDisplay

```cpp
void initDisplay(bool flipVertical = true)
```

* `flipVertical` Whether to flip the display vertically. Default is true. Set to false if your display is mounted upside down.

> [!NOTE]
> This function will initialise the display. Furthermore it provides a visual cue to users that something is starting up. It should be called early in the program and soon after the Container instance is created.

#### Container::addPage

```cpp
void addPage(Page *page)
```
* `page` A pointer to a Page object. The page will be added to the menu system and can be navigated to.

> [!NOTE]
> There are 2 built-in page types: `HeroPage` and `ListPage`.

#### Container::setCurrentPage

```cpp
void setCurrentPage(Page &newPage);
```
* `newPage` A reference to an *existing* Page object. The menu will show this page on `start()`.

#### Container::onEvent

```cpp
void onEvent(const Event &event)
```
* `event` An Event object that represents a rotary input events.

> [!NOTE]
> * If you use the [constructor](#containersingleton) that takes in the rotary encoder pins, you don't have to call this function directly. The container will handle the rotary interrupts automatically.
> * Only `EVENT_ID=EVENT_ROT1` and values `ROTARY_EVENT_CW`, `ROTARY_EVENT_CCW`, `ROTARY_EVENT_PUSH` events are recognised.

#### Container::enableScreenSaver

```cpp
void enableScreenSaver(unsigned long timeoutMs)
```
* `timeoutMs` Screen timeout duration in milliseconds. After this duration of inactivity, the screen will show dimmed overlay. Any user interactions (rotary events) will wake up the screen.

> [!NOTE]
> By default, the screen timeout is disabled. 0 will disable the screen timeout.

#### Container::disableScreenSaver
```cpp
void disableScreenSaver()
```

Equivalent to `enableScreenSaver(0)`. Disables the screen timeout functionality.

#### Container::start

```cpp
void start()
```
Starts the menu system. This should be called in *last* after all pages and items are added and other initialisation is done.

#### Container::flipDisplay

```cpp
void flipDisplay(bool flipVertical)
```
* `flipVertical` Whether to flip the display vertically.

### Page

#### Page::Constructor

```cpp
Page(const unsigned char *icon)
```

* `icon` A pointer to an icon byte array that represents this page in the navigation bar.

> [!NOTE]
> * Page is a base class. You should use `HeroPage` or `ListPage` instead of creating Page instances directly.
> * The icon byte array should be in XBM format (128x8 pixels for the navigation bar).

#### Page::enable

```cpp
void enable(bool enabled)
```

* `enabled` Set to true to enable the page, false to disable it.

> [!NOTE]
> When a page is disabled, it will not be accessible through the navigation bar.

#### Page::enabled

```cpp
bool enabled() const
```

Returns true if the page is currently enabled, false otherwise.

#### Page::enableSaveActions

```cpp
void enableSaveActions(void (*onSave)(), void (*onExit)())
```

* `onSave` Callback function that is called when the user confirms saving changes.
* `onExit` Callback function that is called when the user cancels without saving.

> [!NOTE]
> When save actions are enabled, the page will display "Save" and "Exit" icons at the bottom of the screen, allowing users to confirm or cancel their changes.

#### Page::disableSaveActions

```cpp
void disableSaveActions()
```

Disables the save actions functionality. The page will no longer show "Save" and "Exit" icons.

#### Page::getIcon

```cpp
const unsigned char *getIcon() const
```

Returns a pointer to the icon byte array associated with this page.

---

### HeroPage

#### HeroPage::Constructor

```cpp
HeroPage(const unsigned char *icon)
```

* `icon` A pointer to an icon byte array that represents this page in the navigation bar.

> [!NOTE]
> HeroPage is designed for displaying a *single* prominent item. It provides a large, centered display area for the item.

#### HeroPage::addItem

```cpp
void addItem(HeroPageItem &pageItem)
```

* `pageItem` A reference to a HeroPageItem object to be added to this page.

> [!NOTE]
> * HeroPage contains only one item that takes up most of the screen space.
> * Use `HeroPageItem` type for items on a HeroPage.
> * Any subsequent calls to `addItem()` will replace the previous item registered on the page.

---

### ListPage

#### ListPage::Constructor

```cpp
ListPage(const unsigned char *icon)
```

* `icon` A pointer to an icon byte array that represents this page in the navigation bar.

> [!NOTE]
> ListPage is designed for displaying multiple items in a scrollable list. Users can navigate through items using the rotary encoder.

#### ListPage::addItem

```cpp
void addItem(PageItem &pageItem)
```

* `pageItem` A reference to a PageItem object to be added to this page.

> [!NOTE]
> * ListPage can contain multiple items that are displayed in a vertical list.
> * Use `PageItem` type for items on a ListPage.
> * Users can scroll through items using the rotary encoder.

---

### Item

#### Item::Constructor

```cpp
Item(const char *label, void (*onValueChange)(Item *item, const Event *event))
```

* `label` The label text for the item that will be displayed on the screen.
* `onValueChange` Callback function that is called when the item value changes or receives events.

> [!NOTE]
> * Item is a base class. You should use `PageItem` or `HeroPageItem` instead of creating Item instances directly.
> * The callback will be called when an item is in focus and receives a rotary encoder event.

#### Item::onValueChange

```cpp
void (*onValueChange)(Item *item, const Event *event)
```

Public member variable that holds the callback function pointer.

> [!NOTE]
> This callback is invoked when the item receives events (such as rotary encoder changes) and on [Container::start()](#containerstart).

#### Item::isEnabled

```cpp
bool isEnabled() const
```

Returns true if the item is currently enabled, false otherwise.

#### Item::setEnabled

```cpp
void setEnabled(bool enabled)
```

* `enabled` Set to true to enable the item, false to disable it.

> [!NOTE]
> When an item is disabled, it may be displayed differently or skip event handling.

---

### PageItem

#### PageItem::Constructor

```cpp
PageItem(const char *label, void (*onValueChange)(Item *item, const Event *event))
```

* `label` The label text for the item that will be displayed on the screen.
* `onValueChange` Callback function that is called when the item value changes or receives events.

> [!NOTE]
> * PageItem is designed for use with `ListPage`.
> * Multiple PageItems can be added to a ListPage to create a scrollable menu.

---

### HeroPageItem

#### HeroPageItem::Constructor

```cpp
HeroPageItem(const char *label, void (*onValueChange)(Item *item, const Event *event))
```

* `label` The label text for the item that will be displayed on the screen.
* `onValueChange` Callback function that is called when the item value changes or receives events.

> [!NOTE]
> * HeroPageItem is designed for use with `HeroPage`.
> * It renders in a larger, more prominent style suitable for hero sections.
