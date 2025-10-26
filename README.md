# Packet-Asset-Extractor
A python assets extractor built fully in python, with a fully custom dark-mode ui.

#### 1. Explorer Tab
Browse, search, export, import, and save all objects in the assets file.

**Controls:**
- **Search Bar** - Filter by Object ID or Name
- **Type Filter** - Filter by asset type (TextAsset, Sprite, etc.)
- **Quick Filters** - "TextAssets Only" and "Show All" buttons
- **Objects Table** - View all objects with ID, Type, Name, Size
- **Export Selected to XML** - Export selected objects
- **Export All to XML** - Export all TextAssets
- **Import from XML** - Import modified XML back to assets
- **Save Assets** - Save modifications to new assets file

**Features:**
- Auto-populates when assets are loaded
- Real-time search and filtering
- Multi-select for batch export
- Dynamic column resizing
- Full asset modification workflow (export → edit → import → save)

#### 2. Search XMLs Tab
Search through extracted XML files for specific content.

**Controls:**
- XML Directory - Select directory with extracted XMLs
- Search Term - What to search for (optional - leave empty to find all)
- Search Field - Which field to search (attribute, element name, or 'all')
- Quick Select Buttons - All, ID, Type, Display
- Exclude Files - Comma-separated filenames to skip
- Search XMLs Button - Start search

**Features:**
- Search attributes (type, id, displayId, etc.)
- Search element tag names (DefaultAngle, MinDamage, etc.)
- Search text content inside elements
- File exclusion for faster searches
- Results in sortable table format
- Double-click for complete attribute details
- Path ID tracking in results

#### 3. Compare Assets Tab
Compare two different resources.assets files to find changes.

**Controls:**
- First Assets File - Browse and select first file
- Second Assets File - Browse and select second file
- Load Both Files Button - Load both assets
- Compare XMLs Button - Start comparison
- Comparison Results - Shows all differences

**Features:**
- Finds added, removed, and modified XMLs
- Highlights attribute changes
- Shows before/after values
- Export comparison results
- Real-time comparison progress


#### 4. Planned Features
Exporting of other asset file types, currently only TextAsset is supported.
