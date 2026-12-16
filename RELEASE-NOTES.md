# Earlier release notes

The notes for versions before the current one. The app was called KnowledgeFoundry until version 0.8.0, when it became ExperienceForge, so these notes use the old name. The notes for 0.7.0, 0.7.2 and 0.7.5 were not kept.

## 0.8.0 to 0.8.2 (everything since 0.7.6)

- **Plugins.** ExperienceForge now has a plugin system. A plugin is a small add-on that gives the app a new ability, and anyone can write one. Five are ready to download from https://github.com/jasonlearningpro/ExperienceForge/tree/main/plugins:
  - **Objectives:** link each quiz question to the objective it tests, check that every objective is tested, and show learners a chart of how they did on each one.
  - **Scoring modes:** full credit only for a right answer on the first try, and partial credit for a partly right multiple-answer question.
  - **3D model viewer:** shows a 3D model on a screen that learners can turn.
  - **Course help panel:** adds a Help button to the player with the keys that work and how to turn captions on.
  - **Easy-to-read looks:** large-print player looks, extra-large captions with strong contrast, and an easy-to-read font.
- **Install and manage plugins in Help → Plugins.** Install one from a zip, see what it is allowed to do, and uninstall it. Plugins run in a locked room, so they can't reach your files or the network. A course that needs a plugin you don't have still opens and tells you which one is missing. The **For plugin authors** tab is a guide to writing your own, and a plugin can add its own pages to the user guide.
- **Plugins can remember what you do inside them.** A plugin that draws its own parts, such as a diagram, can now save where you moved things, so they stay put when you save and reopen the course. This is for people who write plugins; the plugin guide in Help → Plugins → For plugin authors explains it.
- **A course can carry its own plugins.** In Help → Plugins, tick **Carry it inside the course file** next to a plugin the course uses, then save. When someone opens the course without that plugin installed, ExperienceForge asks first (**This course includes plugins**: Allow these plugins, or Do not allow). Published courses carry their plugins too, and Check course lists the plugin code in them.
- **A fourth example course, Spot the Phish,** is in Help → Example courses. It uses two plugins, Objectives and Course help panel, and carries them. You can also play it in your browser, with nothing to install: https://jasonlearningpro.github.io/ExperienceForge/spot-the-phish/
- **The app is now called ExperienceForge** (it was KnowledgeFoundry), with a new logo and icon. Courses save as `.eforge` files. Your older `.kfoundry` courses still open, and saving one asks where to put a new `.eforge` copy, so the old file is never written over. Your plugins folder, templates and recent list come across the first time the new app opens. This installer is separate from the old one: the old KnowledgeFoundry stays installed until you uninstall it.
- **3D models.** Import a `.glb` or `.stl` file on the Assets tab, and the 3D model viewer plugin shows it on a screen that learners can turn by dragging, with buttons or with keys.
- **Transcripts.** Each screen has a Transcript box in Properties, which can start your captions. The player has a Transcript button so learners can read the screen's words, or the whole course, and save them as a text file.
- **Boxes around cards on the Flow Canvas.** Draw a labeled group around the cards that belong together. Dragging a group takes its cards along, and you can resize it. Click anywhere else, or press Esc, and its handles go away.
- **Views.** A View button at the top right switches between Flow View, Screen Preview Stage View, Horizontal Split View and Vertical Split View, and keeps up to three layouts of your own as User Views. A fifth color scheme, Crimson Charcoal, is in Appearance.
- **The two stage toolbars** (Add and the selected item's tools) now start docked in the top rows and stay put. You can float, dock or turn either one.
- **Item widths on a phone.** Each item can take 25%, 50%, 75% or 100% of the width, and items that fit share a row.
- **The tabs down the right edge** are in two columns, so all nine fit in a normal window. Reading Order has its own tab.
- **Clearer quiz buttons.** Quiz, Question, Quiz questions, Results and Question bank now explain in their tooltips what each makes and when to use it, and the user guide has the same explanation.
- **A 60-day test window,** up from 35.
- The user guide is updated throughout, in the app and online at https://jasonlearningpro.github.io/ExperienceForge/
- Fixed: on a phone, the question pages, the clue spots, the inbox and the title screen of Spot the Phish drew wrong, and a pop-up on a quiz page showed a "Close" button nobody added.
- Fixed: in the preview, a clue pop-up's button was hidden under the playback bar, so only the first clue could be opened.
- Fixed: the results page in Spot the Phish squeezed its chart into a small scrolling box.
- Fixed: Check course warned about reading order on a screen made of two layouts, such as an accordion.
- Fixed: a results page didn't show in the preview after a question page with added items.
- Fixed: the window went black now and then while the floating tools were being moved.
- Fixed: the title bar showed a generic icon when the app was run from its folder.
- Various other bug fixes.

## 0.7.6 (everything since 0.7.4)

- **Buttons, videos and pop-ups on quiz pages.** Add a button or a video to a question, results or introduction page, then use triggers to open a pop-up or panel, show or hide an item, or play a video or sound. A bar above the stage switches between the page and each pop-up while you design it. The player's own Submit, Next and Try again buttons still work, so a learner can answer without opening anything.
- **Words, pictures and shapes on quiz pages.** Put a logo, a panel behind the question or a note on any quiz page, in front of or behind the quiz items.
- **Much more styling for quiz page items.** Every item has Font, Corners, Border and Shadow, and items that are only words can have a panel behind them.
- **Zoom the editing stage** with the zoom box in the stage bar, Ctrl+plus, Ctrl+minus, Ctrl+0, or Ctrl with the mouse wheel. It works on screens, pop-ups and quiz pages.
- **Four new color schemes for the editor:** Foundry Warm Slate, Blueprint Navy, Studio Parchment and Synth-Chroma. Pick one in the Appearance list at the bottom right of the window or under View → Appearance.
- **Shadow distances are now labeled Horizontal and Vertical,** with help text on which way a positive or negative number moves the shadow.
- **The example courses show the new features.** Each one has a button on its quiz pages that opens a pop-up or panel: a hint in Safety First, the call video in Handling a Difficult Call, and a "Why do we ask?" panel in Your First Week.
- Check course checks the new quiz page items the same way it checks a screen, and says which page a problem is on.
- Fixed: Check course said a picture used only on a quiz page wasn't used, even though it was exported with the course.

## 0.7.4

- **Quiz pages are designed on the stage.** The question page, results page and introduction page of a quiz are laid out like any other screen. A quiz node can have its own design. Start from one of 13 built-in layouts or save your own as a template.
- **Mix the answers again on Try again** is a new option for each question.
- **Shadows** for text, pictures and shapes: color, distance, blur and opacity. The controls are in Properties and in the floating tools on the stage.
- **Light, Dark and System** for the editor itself.
- **Hotspots on a phone:** a picture can keep its markers in place instead of stacking them in a list.
- **The four player button shapes now look different.** Ghost is the bare icon with no background.
- **The user guide has pictures on every page,** in the app and online at https://jasonlearningpro.github.io/ExperienceForge/
- Check course now also warns about text that is hard to read against the shape behind it.
- Fixed: items piling up on top of each other on a phone when the pointer moved over them.
- Fixed: the pop-ups in the Safety First example were blank.
- Fixed: Check course findings and the Layers panel can be used with the keyboard, and dialogs keep Tab inside them.
- Fixed: a selected video's heading said Image.
- The Assets tab has an icon on each import button, and tooltips across the app are shorter and more consistent.

Republish your courses to get the player fixes.
