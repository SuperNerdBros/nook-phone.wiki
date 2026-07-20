# Nook Phone Changelog

All notable updates and fun new features for your NookPhone will be documented right here! Yes, yes!

## [2026-07-20] Map App Emoji Repair

### Fixed
- **Map App Emoji Corruption**: Restored correct building emojis in the Places bar of the Map App (which had display issues showing raw codes like `83cudfdb`). Added backend slash-preservation on database saves and a self-healing client routine to repair existing broken user states on startup.

## [2026-07-19] NookLink Infrastructure Boost

### Changed
- **Notice Board Redesign**: Replaced the generic horizontal scrollbar with a Switch Board button that launches a full-screen, corkboard-styled Resident Notice Board. Boards are represented as pinned flyer notes with pushpins, custom stamps (Isabelle ribbon, Tom Nook leaf, KK Slider guitar, Blathers owl, island house, etc.), and animated activity indicators.
- **NookPhone+ Upgrades**: The Premium Upsell Modal now features a sleek new cellular signal icon to better represent your upgraded connection.
- **Immersion Pricing**: We've updated our premium service displays! All NookPhone+ services are now properly billed in Bells (50,000 Bells) instead of that confusing other currency. Yes, yes!
- **Species Filter Layout**: Increased the size of emojis in the species filter grid of the Contacts app to `text-4xl` (36px) and reduced column gap spacing to optimize space usage.
- **Island Status Selection**: Replaced the "Move In / Evict" toggle button with a 3-way segmented radio button style control tracking Resident, Former Resident (Moved Out), and Non-Resident statuses. Updated the quick-action Home icon on the contacts list to display as a green house for active residents, orange house for former residents, and outline house for non-residents.

### Fixed
- **Quick Settings Updates**: Fixed a lag where toggling 24-Hour Time in settings didn't apply to the status bar and lock screen clocks until the next minute. Clocks now update instantly when settings change.
- **Letter Compose Reset**: Fixed an issue where the compose letter view did not close/transition after sending a letter. This was caused by the app checking for `result.id` instead of the correct `result.dm_id` returned by the backend REST API.
- **Bulletin Board Improvements**: We've ironed out a few wrinkles in the Bulletin Board system. Creating new boards and subscribing to updates should now be smoother than a freshly ironed shirt!
- **Seamless Navigation**: The Bulletin Board app will now automatically whisk you away to your newly created boards instead of dropping you back in the main menu.
- **Smart Board Selection**: When pinning a new notice, the app will now helpfully pre-select the board you were just looking at.

## [2026-07-18] ABD Service Updates

### Added
- **ABD Loan Payments**: Nook Inc. has introduced service fees! Premium NookPhone+ islanders will get a nice 500,000 Bells allowance from Tom Nook, but watch out—your monthly cell phone service bill of 50,000 Bells is due! You'll get friendly reminders from Tom Nook himself if you forget to pay using the new payment screen in the ABD app.

### Changed
- **Messages App Scrollbar**: We've updated the scrollbar in the Messages app to feature a sleek new translucent red design that matches your aesthetic perfectly. No more boring standard scrollbars!
- **Cellular Status Icon**: For our premium NookPhone+ members, the cellular signal icon at the top of your screen will now glow a brilliant green. Stay connected!
- **Nook Shopping Updates**: Navigating the Nook Shopping app is easier than ever! You can now press and hold the `+` or `-` buttons to quickly add or remove 10 items at a time from your storage, wishlist, or trade lists.

### Fixed
- **App Fixes**: We've squashed a few pesky bugs in the external apps and Gyroid donation screens to keep your NookPhone running smoother than a freshly caught sea bass!
- **Best Friends App Icons**: The refresh and close buttons in the Best Friends app were a little hard to see, so we gave them a fresh peach-colored coat of paint. Much better!

## [2026-07-15] NookPhone+ Rewards Program

### Added
- **NookPhone+ Rewards**:
  - We've synced your hard-earned Bells with the central Nook Mileage system!
  - You'll now automatically earn reward points as you unlock new DIY recipes, meet new villagers, make best friends, and catch critters! Yes, yes!
  - These special progression features are exclusive to our wonderful NookPhone+ subscribers.
- **Community Reviews**: The Recycle Box app now features a bustling community review section! See what your fellow islanders think about the latest apps and leave your own star ratings and comments.
- **Villager Gift Giving**: You can now send gifts to your favorite neighbors directly from the Contacts app! Search for the perfect item, send it over, and see how much they love it with a visual heart rating and a personalized reaction.
- **Under the Hood**: Our engineers at Nook Inc. (with some help from Cyrus!) have made the NookPhone OS even more robust and reliable.

## [2026-07-10] Nook Shopping Expansion

### Added
- **Nook Shopping Lists**: You can now organize your Nook Shopping app with dedicated "In Storage", "Wishlist", and "For Trade" lists. Keep track of your growing collection and order directly from the catalog using Bells!
- **Storage Categories**: Finding the perfect piece of furniture is a breeze now that Nook Shopping items are organized by official storage categories, like Housewares, Wall-mounted, and Fashion!

### Changed
- **Contact List Interactions**: You can now quickly favorite your Best Friends (with a star!) or mark villagers as island residents (with a little house!) directly from the main contacts list. We even added a handy counter so you know exactly how many neighbors you have!
- **Standardized Buttons**: We've unified the look and feel of header buttons across all 19 NookPhone apps, making everything feel much more cohesive.
- **Shopping Item Details**: We brought back the classic split-screen layout when viewing item details in the Nook Shopping app, giving you a better view of both the item and your counters.
- **Catalog Speed Boost**: We've optimized how the Nook Shopping catalog loads, making browsing your daily items faster than ever!

### Fixed
- **DIY Recipes Polish**: Swept up some leftover sawdust in the DIY Recipes app to ensure your crafting experience is top-notch!

## [2026-07-05] NookPhone OS Launch!

### Added
- **NookPhone+ App Access**: Everyone can now install third-party apps, but you'll need a NookPhone+ subscription to open them! Apps you can't access will have a little lock icon, and tapping them will let you know how to upgrade.
- **Search & Discovery**: Our resident data-miners (looking at you, Blathers!) have optimized how the NookPhone OS communicates with the outside world, making it much easier to find all the amazing apps available.
- **Privacy & Terms Apps**: We care about your privacy! We've added dedicated Privacy Policy and Terms of Service apps with all the cozy details on how we handle your passport info, inventory, and chat logs. Free and PRO accounts have slightly different backup features, so be sure to give it a read!
- **Default NookOS Apps**: Your NookPhone now comes pre-loaded with all 17 essential apps right out of the box, including Camera, Nook Miles, Critterpedia, DIY Recipes, Nook Shopping, and more! Plus, you can now rate and review these apps in the Recycle Box directory.
- **Critterpedia Web App**: The incredible ACNH Critterpedia is now officially listed in the app directory!
- **Happy Island Designer**: We've seamlessly integrated the Happy Island Designer app directly into your NookPhone, complete with custom routing to keep things organized.

### Changed
- **Emoji Updates**: We've updated the emojis for our Rhinoceros and Bear cub friends in the Contacts app, and gave the species filters a cleaner, bolder look!
- **Icon Polish**: The Changelog app icon now has its proper soft-blue background, and all sub-apps now display their official icons right in the header!
- **Page Navigation**: We've added those classic yellow and orange navigation arrows to the home screen, making it super easy to flip between your app pages.
- **Web App Headers**: We've cleaned up the headers for all external web apps, moving the website links to a dedicated button and giving descriptions their proper space.
- **Passport Glow-Up**: The Passport app header has been updated to a lovely, natural green theme that matches its launch screen!
- **Default Dock Apps**: Your bottom dock now defaults to Call, Contacts, and Settings apps.
- **Full Villager Photos**: The Contacts app now shows beautiful, full-body portraits of your island neighbors instead of just their faces!
- **Custom Designs**: The Custom Designs app now uses the fantastic Animal Crossing Pattern Tool and features our lovely new web app header styling.
- **App Title**: The application title officially says "Nook Phone" now.

### Fixed
- **Camera Filters**: Fixed a glitch in the Camera app so your fabulous custom filters will properly apply and save to your photos!
- **Visual Glitch Fixes**: Fixed issues with gift picker placement, Island Designer asset paths, and some tricky scrolling bugs that were pushing the bottom dock off-screen. We also removed the unnecessary "NookLink" label from the top bar.
