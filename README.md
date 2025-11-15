# Image Sorter

A lightweight image sorting utility for quickly tagging and organizing photos. Perfect for when you need to flip through images and sort them into categories without the overhead of Adobe Lightroom.

## Features

- Fast keyboard-driven image browsing
- Customizable tagging system
- Non-destructive (uses sidecar files)
- Progress tracking
- Export and summarization tools
- Auto-advance after tagging

## Installation

1. Ensure you have Python 3.7+ installed
2. Install required dependencies:

```bash
pip install pillow
```

## Usage

### Basic Usage

1. Run the image sorter:

```bash
python image_sorter.py
```

2. Select a folder containing images
3. Use keyboard shortcuts to navigate and tag images

### Keyboard Shortcuts

- `←` Previous image
- `→` Next image
- `1` Tag as "keep"
- `2` Tag as "delete"
- `3` Tag as "edit"
- `4` Tag as "favorite"
- `U` Remove all tags from current image
- `ESC` Quit application

## Configuration

Edit [config.json](config.json) to customize your tags:

```json
{
  "tags": {
    "1": {"name": "keep", "description": "Keep this image"},
    "2": {"name": "delete", "description": "Delete this image"},
    "3": {"name": "edit", "description": "Needs editing"},
    "4": {"name": "favorite", "description": "Favorite image"}
  },
  "image_extensions": [".jpg", ".jpeg", ".png", ".gif", ".bmp", ".tiff", ".webp"],
  "window_title": "Image Sorter"
}
```

You can add more tags by adding entries with different keys (5, 6, 7, etc., or letters).

## Tag Storage

Tags are stored in sidecar JSON files next to each image:

```
my_photo.jpg
my_photo.jpg.tags.json
```

This keeps your original images unmodified and makes it easy to version control or transfer tags.

## Exporting Results

Use the export script to summarize or export your tagging results:

### View Summary

```bash
python export_tags.py "path/to/your/images"
```

### Export to JSON

```bash
python export_tags.py "path/to/your/images" --json output.json
```

### Export to Text File

```bash
python export_tags.py "path/to/your/images" --text report.txt
```

### Copy Images to Tag Folders

Organize images into subfolders based on tags:

```bash
python export_tags.py "path/to/your/images" --copy
```

This creates folders like `keep/`, `delete/`, `edit/`, etc., and copies tagged images into them.

## Example Workflow

1. Run `python image_sorter.py`
2. Select your photo folder
3. Quickly flip through images, pressing `1` for keepers, `2` for deletions
4. When done, run `python export_tags.py "path/to/images" --copy`
5. Delete the contents of the `delete/` folder
6. Your `keep/` folder now has your selected images

## Tips

- The application auto-advances to the next image after tagging
- You can tag an image with multiple tags by pressing different keys before advancing
- Use `U` to untag if you make a mistake
- Sidecar files are small JSON files - safe to commit to version control

## Requirements

- Python 3.7+
- Pillow (PIL)
- tkinter (usually included with Python)

## License

Free to use and modify as needed.
