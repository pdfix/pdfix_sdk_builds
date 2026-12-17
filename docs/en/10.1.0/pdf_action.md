<div id="md-title">

# PDFix Batch Actions

Custom PDF actions automate the editing of PDFs and resolve various accessibility issues, streamlining document editing and remediation. This approach enhances efficiency and simplifies tasks by eliminating the need for programming skills. By utilizing a bespoke sequence of actions, you can process PDF documents tailored to your specific requirements

```
{
    "title": "PDFix Batch Action Example",
    "desc": "Custom action sequence to re-tag the PDF document and set the PDF/UA identifier",
    "actions": [
        {
            "name": "clear_structure",
            "params": [
                {
                    "name": "clear_tags",
                    "value": true
                },
                {
                    "name": "clear_struct_tree",
                    "value": true
                },
                {
                    "name": "clear_bookmarks",
                    "value": false
                }
            ]
        },
        {
            "name": "add_tags",
            "params": [
                {
                    "name": "standard_attrs",
                    "value": false
                },
                {
                    "name": "sequential_headings",
                    "value": true
                }
            ]
        },
        {
            "name": "set_pdf_ua_standard",
            "params": [
                {
                    "name": "part_number",
                    "value": "auto"
                }
            ]
        }
    ]
}
```

</div>

<div id="md-toc">

## Index

<div id="md-toc-accessibility">

__Accessibility__: [PDFix Validation](#pdfix-validation), [Fix Role Mapping](#fix-role-mapping), [Set Variable](#set-variable), [AutoTag](#autotag), [Clear Document Structure](#clear-document-structure), [Fix ID Tree](#fix-id-tree), [Fix Parent Tree](#fix-parent-tree), [Fix Structure](#fix-structure), [Fix Headings](#fix-headings)

</div>

<div id="md-toc-annotations">

__Annotations__: [Fix File Attachment AFRelationship](#fix-file-attachment-afrelationship), [Fix Annotation PUA Strings](#fix-annotation-pua-strings), [Fix Text Field RV](#fix-text-field-rv), [Fix GoTo Structure Destination](#fix-goto-structure-destination), [Fix Media Clip](#fix-media-clip), [Set Tab Order](#set-tab-order), [Fix Fonts for Form Filling](#fix-fonts-for-form-filling), [Tag Annotations](#tag-annotations), [Set Annotation Contents](#set-annotation-contents), [Set Annotation Flag](#set-annotation-flag), [Remove Annotation Properties](#remove-annotation-properties), [Flatten Annotations](#flatten-annotations), [Create Web Links](#create-web-links), [Delete Annotations](#delete-annotations)

</div>

<div id="md-toc-bookmarks">

__Bookmarks__: [Delete Bookmarks](#delete-bookmarks), [Create Bookmarks](#create-bookmarks)

</div>

<div id="md-toc-content">

__Content__: [Set Content Language](#set-content-language), [Remove Content Properties](#remove-content-properties), [Delete Content](#delete-content), [Artifact Content](#artifact-content), [Flatten Form XObjects](#flatten-form-xobjects), [Fix Content Marks](#fix-content-marks), [Set Content Color](#set-content-color), [Split Content](#split-content)

</div>

<div id="md-toc-conversion">

__Conversion__: [PDF to HTML](#pdf-to-html), [PDF to JSON](#pdf-to-json), [PDF to EPUB](#pdf-to-epub), [PDF to Markdown](#pdf-to-markdown)

</div>

<div id="md-toc-fonts">

__Fonts__: [Fix Fonts](#fix-fonts), [Set Charcode Unicode Mapping](#set-charcode-unicode-mapping)

</div>

<div id="md-toc-list">

__List__: [Fix List Tag](#fix-list-tag), [Set List Numbering](#set-list-numbering)

</div>

<div id="md-toc-metadata">

__Metadata__: [Set Document Properties](#set-document-properties), [Set Custom Metadata](#set-custom-metadata), [Set PDF Version](#set-pdf-version), [Set PDF/UA Standard](#set-pdf/ua-standard), [Set MarkInfo and Suspects](#set-markinfo-and-suspects), [Fix Optional Content](#fix-optional-content), [Fix XMP Metadata](#fix-xmp-metadata), [Fix Associated File Descriptions](#fix-associated-file-descriptions), [Fix Display Document Title](#fix-display-document-title), [Set Document Language](#set-document-language), [Set Title](#set-title)

</div>

<div id="md-toc-pages">

__Pages__: [Rotate Page](#rotate-page), [Normalize Page Orientation](#normalize-page-orientation), [Split Pages](#split-pages), [Insert Pages](#insert-pages)

</div>

<div id="md-toc-table">

__Table__: [Fix Table Tag](#fix-table-tag), [Set Table Cells Attributes](#set-table-cells-attributes), [Set Table Summary](#set-table-summary)

</div>

<div id="md-toc-tags">

__Tags__: [Fix Caption Position](#fix-caption-position), [Fix Tag PUA Strings](#fix-tag-pua-strings), [Fix FENote](#fix-fenote), [Fix TOCI Ref](#fix-toci-ref), [Fix Formula MathML AF](#fix-formula-mathml-af), [Apply Standard Tags](#apply-standard-tags), [Set Role Mapping](#set-role-mapping), [Delete Tags](#delete-tags), [Move Tags](#move-tags), [Merge Tags](#merge-tags), [Rename Tags](#rename-tags), [Tag Text](#tag-text), [Wrap Tags](#wrap-tags), [Set Tag Language](#set-tag-language), [Set Expansion Text](#set-expansion-text), [Set Tag Title](#set-tag-title), [Set Tag ID](#set-tag-id), [Set Tag BBox](#set-tag-bbox), [Set Alternate Description](#set-alternate-description), [Set Actual Text](#set-actual-text), [Fix Placement](#fix-placement), [Fix Document Tag](#fix-document-tag), [Fix Link Tag](#fix-link-tag), [Remove Tag Properties](#remove-tag-properties), [Set Tag Attributes](#set-tag-attributes), [Fix Spaces](#fix-spaces)

</div>

</div>

<div id="md-accessibility">

## Accessibility

### PDFix Validation

`pdfix_validation`

Check that the content, the tag tree and the ParentTree are linked correctly and save an XML report

#### params:

- `input_pdf` (file_path) __Input PDF__ - Specify the input PDF file path

- `output_xml` (file_path) __Output XML__ - Specify the output XML file path of the report

- `rules` (string) __Rules__ - Regular expression selecting the rules by their id

- `max_failures` (int) __Failed checks limit__ - Number of failed checks after which further ones are not counted, -1 for no limit

- `max_failures_displayed` (int) __Rule failed checks limit__ - Number of failed checks listed per rule, -1 for no limit

#### example:
```
{
    "name": "pdfix_validation"
}
```
### Fix Role Mapping

`remove_standard_tags_mapping`

Resolve issues in the document Role Map and (PDF 2.0+) Namespaces RoleMapNS: remove standard-type remaps, break circular chains, clear unused entries, and fix same-namespace RoleMapNS pairs.

#### params:

- `standard_role_mapping` (bool) __Remove standard tags mapping__ - Remove role mapping of standard structure types

- `circular_role_mapping` (bool) __Remove circular role mapping__ - Detect and remove circular role mappings that is explicitly permitted

- `clear_rolemap` (bool) __Clear Role Map__ - Clear the role map specified in the structure tree root

#### example:
```
{
    "name": "remove_standard_tags_mapping",
    "params": [
        {
            "name": "standard_role_mapping",
            "value": true
        },
        {
            "name": "circular_role_mapping",
            "value": true
        },
        {
            "name": "clear_rolemap",
            "value": true
        }
    ]
}
```
### Set Variable

`set_var`

Store a document fact as a session variable for later steps in the same custom action. The variable name matches the selected source (for example is_tagged). Values last only for one Run and are referenced from a step when expression.

#### params:

- `name` (string) __Variable__ - Document fact to capture. The session key equals this name (for example is_tagged → ($is_tagged==false), author → ($author=~indesig)).

  - __is_tagged__  - True when MarkInfo Marked is set and the structure tree has at least one child (same test AutoTag uses with Overwrite off).
  - __num_pages__  - Number of pages in the document.
  - __has_text__  - True when any page has text in any rendering mode. Invisible text (rendering mode 3) counts, so a scan with an OCR layer is true.
  - __has_annots__  - True when any page has at least one annotation.
  - __has_form_widgets__  - True when the document has at least one AcroForm field.
  - __has_author__  - True when the Author document property is non-empty.
  - __author__  - Author document property text.
  - __has_title__  - True when the Title document property is non-empty.
  - __title__  - Title document property text.
  - __has_subject__  - True when the Subject document property is non-empty.
  - __subject__  - Subject document property text.
  - __has_keywords__  - True when the Keywords document property is non-empty.
  - __keywords__  - Keywords document property text.
  - __has_producer__  - True when the Producer document property is non-empty.
  - __producer__  - Producer document property text.
  - __has_creator__  - True when the Creator document property is non-empty.
  - __creator__  - Creator document property text.
  - __has_lang__  - True when the document catalog Lang entry is non-empty.
  - __lang__  - Document catalog Lang value (BCP 47).
  - __has_pdf_ua__  - True when XMP pdfuaid:part is present.
  - __pdf_ua__  - XMP pdfuaid:part value (for example 1 or 2). Empty when absent.


#### example:
```
{
    "name": "set_var",
    "params": [
        {
            "name": "name",
            "value": "is_tagged"
        }
    ]
}
```
### AutoTag

`add_tags`

Automatically add accessibility tags to an untagged document

#### params:

- `template` (template) __Template__ - Layout template that controls how content is recognized and tagged. Load from a file or edit the template JSON inline. Leave empty to use the default template. Not used when Preflight is enabled.

- `preflight` (bool) __Preflight__ - Analyze pages and apply the results to the default template before tagging. The Template is not used when enabled

- `standard_attrs` (bool) __Add Layout Attributes__ - Add all detected layout attributes

- `sequential_headings` (bool) __Sequential Heading Levels__ - Keep headings in sequentially descending order

- `overwrite` (bool) __Overwrite__ - Replace existing tag structure if it already exist

#### example:
```
{
    "name": "add_tags",
    "params": [
        {
            "name": "template",
            "value": ""
        },
        {
            "name": "preflight",
            "value": false
        },
        {
            "name": "standard_attrs",
            "value": false
        },
        {
            "name": "sequential_headings",
            "value": false
        },
        {
            "name": "overwrite",
            "value": true
        }
    ]
}
```
### Clear Document Structure

`clear_structure`

Clear tagging and navigation data from the document. Choose which parts to remove: page tags, the structure tree, and/or bookmarks.

#### params:

- `clear_tags` (bool) __Clear Content Marks__ - Removes MCIDs and marked-content tags from all pages.

- `clear_struct_tree` (bool) __Clear Structure Tree__ - Removes the structure tree (role map and parent tree).

- `clear_bookmarks` (bool) __Clear Bookmarks__ - Removes all bookmarks from the document.

#### example:
```
{
    "name": "clear_structure",
    "params": [
        {
            "name": "clear_tags",
            "value": true
        },
        {
            "name": "clear_struct_tree",
            "value": true
        },
        {
            "name": "clear_bookmarks",
            "value": true
        }
    ]
}
```
### Fix ID Tree

`fix_id_tree`

Repair the document ID tree to restore valid references for structure elements and tagged content

#### example:
```
{
    "name": "fix_id_tree"
}
```
### Fix Parent Tree

`fix_parent_tree`

Rebuild the structure ParentTree so MCID-to-parent mappings are consistent with the current structure tree, and point the parent link (/P) of every tag to the tag that contains it.

#### example:
```
{
    "name": "fix_parent_tree"
}
```
### Fix Structure

`fix_tag_tree`

Clean up the tag tree and the marks on page content: remove broken, duplicate and nested links, marks that no tag uses, and empty tags left behind; fix content that is tagged and marked as an artifact at the same time; rename content marks to match their tags; record a missing page; and rebuild parent and ID links.

#### params:

- `remove_broken_references` (bool) __Remove broken references__ - Remove MCID, MCR and object reference entries in tags that point to nothing on their page or repeat an earlier entry, and strip content MCIDs that have no matching structure tag.

- `tag_names` (tag) __Delete empty tags after cleanup__ - Which empty tags to delete after broken MCID/MCR cleanup. Matching tags may be removed when they have no remaining children. The Document root is never deleted.

- `repair_invalid_tags` (bool) __Repair invalid tags__ - Fix wrongly tagged content: content marked as both Artifact and tagged, an MCID used more than once, tagged content nested through a Form XObject, and a tagged Form XObject painted more than once (each placement gets its own copy). PDF 2.0 content of an Artifact tag is kept.

- `sync_tag_names` (bool) __Sync content tag names__ - Rename the marked-content tag that carries the MCID to the linked structure tag's mapped type (for example content mark H1 when the structure tag is P). The structure tag type stays unchanged.

- `fix_duplicate_ids` (bool) __Fix duplicate tag IDs__ - Give a new unique ID to tags repeating the ID of an earlier tag, keep table header connections within their table, and rebuild the IDTree.

#### example:
```
{
    "name": "fix_tag_tree",
    "params": [
        {
            "name": "remove_broken_references",
            "value": true
        },
        {
            "name": "tag_names",
            "value": "^(?!H$|H\\d$|TH$|TD$).*"
        },
        {
            "name": "repair_invalid_tags",
            "value": true
        },
        {
            "name": "sync_tag_names",
            "value": true
        },
        {
            "name": "fix_duplicate_ids",
            "value": true
        }
    ]
}
```
### Fix Headings

`fix_headings`

Repair logical heading structure for accessibility (PDF/UA): optional H1–H6 from style, then fix invalid level sequence (no skipped levels).

#### params:

- `fix_heading_levels` (bool) __Assign heading levels (H1–H6)__ - Infer H1–H6 from font style and leading numbering for generic **H** tags before sequence repair.

- `renumber_headings` (int) __Fix heading structure__ - How to correct invalid heading levels after assignment (PDF/UA: headings follow a logical sequence; levels must not skip).

  - __0__  - Replace invalid heading structure with paragraph (P) tags.
  - __1__  - Renumber headings so levels increase without skips.
  - __2__  - Insert empty heading tags to fill skipped levels in the hierarchy.


#### example:
```
{
    "name": "fix_headings",
    "params": [
        {
            "name": "fix_heading_levels",
            "value": true
        },
        {
            "name": "renumber_headings",
            "value": 2
        }
    ]
}
```
</div>

<div id="md-annotations">

## Annotations

### Fix File Attachment AFRelationship

`fix_file_attachment_af`

Ensure each FileAttachment annotation file specification dictionary has an AFRelationship entry (PDF/UA-2 8.9.2.4.10). Missing entries are set to Unspecified.

#### params:

- `annot_types` (annot) __Annotations__ - Which annotation types to update (annotation-type pattern or a template).

- `value` (string) __AFRelationship__ - Name written when AFRelationship is missing on the file specification dictionary.

#### example:
```
{
    "name": "fix_file_attachment_af",
    "params": [
        {
            "name": "annot_types",
            "value": "^FileAttachment$"
        },
        {
            "name": "value",
            "value": "Unspecified"
        }
    ]
}
```
### Fix Annotation PUA Strings

`fix_annot_pua_strings`

Remove or replace Unicode Private Use Area (PUA) code points in annotation Contents strings (PDF/UA-2 8.6).

#### params:

- `annot_types` (annot) __Annotations__ - Which annotation Contents strings are scrubbed (annotation-type pattern or a template).

- `custom_text` (string) __Replacement__ - Text that replaces each PUA code point. Leave empty to strip PUA characters.

#### example:
```
{
    "name": "fix_annot_pua_strings",
    "params": [
        {
            "name": "annot_types",
            "value": ".*"
        },
        {
            "name": "custom_text",
            "value": ""
        }
    ]
}
```
### Fix Text Field RV

`fix_text_field_rv`

For text fields that have an RV (rich value) entry, ensure V is present and textually equivalent to RV (PDF/UA-2 8.10.3.3).

#### params:

- `annot_types` (annot) __Annotations__ - Which widget annotations to update (annotation-type pattern or a template).

- `overwrite` (bool) __Overwrite__ - When enabled, replace an existing V that is not textually equivalent to RV. When disabled, only fill a missing V.

#### example:
```
{
    "name": "fix_text_field_rv",
    "params": [
        {
            "name": "annot_types",
            "value": "^Widget$"
        },
        {
            "name": "overwrite",
            "value": true
        }
    ]
}
```
### Fix GoTo Structure Destination

`fix_goto_structure_dest`

For Link annotation GoTo actions without a structure destination, set /SD to the structure element nearest the view destination. Requires PDF 2.0+.

#### params:

- `annot_types` (annot) __Annotations__ - Which annotation types to update (annotation-type pattern or a template).

- `overwrite` (bool) __Overwrite__ - Replace an existing structure destination (/SD) if present

- `remove_sd` (bool) __Remove Structure Destination__ - Clear /SD from matched Link GoTo actions without changing the view destination (/D)

#### example:
```
{
    "name": "fix_goto_structure_dest",
    "params": [
        {
            "name": "annot_types",
            "value": "^Link$"
        },
        {
            "name": "overwrite",
            "value": false
        },
        {
            "name": "remove_sd",
            "value": false
        }
    ]
}
```
### Fix Media Clip

`fix_media_clip_keys`

Define a MIME type for the media clip annotation file

#### params:

- `ct_key` (string) __Media Clip__ - MIME type written to the media clip CT entry (for example text/plain or video/mp4).

  - __text/plain__  - Set the media clip content type to plain text.
  - __text/html__  - Set the media clip content type to HTML.
  - __image/jpeg__  - Set the media clip content type to JPEG image.
  - __audio/mp3__  - Set the media clip content type to MP3 audio.
  - __video/mp4__  - Set the media clip content type to MP4 video.


#### example:
```
{
    "name": "fix_media_clip_keys",
    "params": [
        {
            "name": "ct_key",
            "value": "text/plain"
        }
    ]
}
```
### Set Tab Order

`set_tabs_key`

Set the tab order key for every page. Every page containing an annotation must have the Tabs key set to S

#### params:

- `tabs_key` (string) __Tabs Key__ - Tab order mode for the page: R (row), C (column), or S (structure).

- `overwrite` (bool) __Overwrite__ - Replace the current tab order key if it already exists

#### example:
```
{
    "name": "set_tabs_key",
    "params": [
        {
            "name": "tabs_key",
            "value": "S"
        },
        {
            "name": "overwrite",
            "value": true
        }
    ]
}
```
### Fix Fonts for Form Filling

`fix_fonts_for_form_filling`

Replace custom or embedded form fonts with standard fonts for reliable filling and display.

#### example:
```
{
    "name": "fix_fonts_for_form_filling"
}
```
### Tag Annotations

`tag_annot`

Tag untagged annotations by placing them in the closest matching tag

#### params:

- `annot_types` (annot) __Annotations__ - Which annotation types to tag (annotation-type pattern or a template).

#### example:
```
{
    "name": "tag_annot",
    "params": [
        {
            "name": "annot_types",
            "value": "^(?!.*Popup).*$"
        }
    ]
}
```
### Set Annotation Contents

`set_annot_contents`

Set an alternative description for an annotation using the Contents key or TU key for widget annotations

#### params:

- `annot_types` (annot) __Annotations__ - Which annotation types to update (annotation-type pattern or a template).

- `alt_type` (int) __Contents__ - Define the source for detecting alternative text

  - __0__  - Set annotation Contents from the custom text parameter.
  - __1__  - Set Contents from text that overlaps the annotation’s bounding box.
  - __2__  - Set Contents from the annotation action destination (for example a URI).
  - __3__  - Generate Contents automatically from annotation properties.
  - __4__  - Set Contents from the text of the structure tag that references the annotation (for example a Link tag).
  - __5__  - Set Contents from the Alt (alternate text) of the structure tag that references the annotation. When that tag has no Alt, use the Alt of its parent tag.


- `custom_text` (string) __Custom Text__ - Enter custom text for the Contents key

- `bbox_padding_x` (float) __Left BBox Padding__ - Adjust horizontal padding (X axis) for the left edge of the BBox

- `bbox_padding_x_right` (float) __ Right BBox Padding__ - Adjust horizontal padding (X axis) for the right edge of the BBox

- `bbox_padding_y_top` (float) __Top BBox Padding__ - Adjust vertical padding (Y axis) for the top edge of the BBox

- `bbox_padding_y` (float) __Bottom BBox Padding__ - Adjust vertical padding (Y axis) for the bottom edge of the BBox

- `overwrite` (bool) __Overwrite__ - Replace the current alternative description if it already exists

#### example:
```
{
    "name": "set_annot_contents",
    "params": [
        {
            "name": "annot_types",
            "value": ".*"
        },
        {
            "name": "alt_type",
            "value": 1
        },
        {
            "name": "custom_text",
            "value": "Decorative"
        },
        {
            "name": "bbox_padding_x",
            "value": 4
        },
        {
            "name": "bbox_padding_x_right",
            "value": 4
        },
        {
            "name": "bbox_padding_y_top",
            "value": 4
        },
        {
            "name": "bbox_padding_y",
            "value": 4
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Set Annotation Flag

`set_annot_flag`

Set, clear, or replace PDF annotation flags (F key) on selected annotations

#### params:

- `annot_types` (annot) __Annotations__ - Which annotation types to update (annotation-type pattern or a template).

- `flag_mode` (int) __Flag Mode__ - Choose how the selected flags are applied to each annotation

  - __0__  - Turn on the selected flags
  - __1__  - Turn off the selected flags
  - __2__  - Set the F key to exactly the selected flags


- `flags` (flag) __Annotation Flags__ - Select annotation flags to set, clear, or replace (PDF Table 165)

  - __1__  - Do not display unknown annotation types without a handler
  - __2__  - Do not display, print, or allow user interaction
  - __4__  - Include the annotation when the page is printed
  - __8__  - Do not scale the annotation appearance with page magnification
  - __16__  - Do not rotate the annotation appearance with page rotation
  - __32__  - Do not display on screen or allow interaction (may still print)
  - __64__  - Do not allow user interaction (ignored for widget annotations)
  - __128__  - Do not allow deletion or position/size changes by the user
  - __256__  - Invert NoView for certain events (e.g. mouse-over display)
  - __512__  - Do not allow the annotation contents to be modified


- `overwrite` (bool) __Overwrite__ - Apply the flag change even when the F key already exists

#### example:
```
{
    "name": "set_annot_flag",
    "params": [
        {
            "name": "annot_types",
            "value": ".*"
        },
        {
            "name": "flag_mode",
            "value": 0
        },
        {
            "name": "flags",
            "value": 0
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Remove Annotation Properties

`remove_annot_data`

Clear selected properties from matched annotations.

#### params:

- `annot_types` (annot) __Annotations__ - Which annotation types to clean (annotation-type pattern or a template).

- `remove_contents` (bool) __Remove Contents__ - Remove the Contents key. For widget annotations, also removes the TU key

- `remove_keys` (string) __Remove Keys__ - Enter other optional annotation dictionary keys to remove, separated by commas. Safe targets include descriptive or metadata entries (T, Subj, RC, M, CreationDate) and optional visual entries (Border, C, BS, CA, BE). On widget annotations, T is the form field name and is never removed. Warning: do not remove required or structural keys (Type, Subtype, Rect, P, StructParent, NM, AP, AS, A, Dest, Popup, IRT) — doing so can corrupt annotations or make the PDF invalid

  - ____  - Leave this value empty (no selection).
  - __T,Subj,RC__  - Clear annotation descriptive keys T, Subj, and RC. Widget field names (T) are kept.
  - __M,CreationDate__  - Clear annotation date keys M and CreationDate.
  - __State,StateModel__  - Clear text-annotation state keys State and StateModel.
  - __Border,C,BS,CA__  - Clear annotation visual style keys Border, C, BS, and CA.


#### example:
```
{
    "name": "remove_annot_data",
    "params": [
        {
            "name": "annot_types",
            "value": ".*"
        },
        {
            "name": "remove_contents",
            "value": true
        },
        {
            "name": "remove_keys",
            "value": "State,StateModel"
        }
    ]
}
```
### Flatten Annotations

`flatten_annot`

Flatten the visual representation of annotations into the content layer. This prevents issues with annotation tagging when interactivity is not needed in a PDF/UA-compliant document

#### params:

- `annot_types` (annot) __Annotations__ - Which annotation types to flatten (annotation-type pattern or a template). Link, Widget, and Popup annotations are commonly excluded.

#### example:
```
{
    "name": "flatten_annot",
    "params": [
        {
            "name": "annot_types",
            "value": "^(?!.*Link|.*Widget|.*Popup).*$"
        }
    ]
}
```
### Create Web Links

`create_web_links`

Create link annotations from web addresses and email patterns found in the page content

#### params:

- `url_regex` (string) __URL Pattern__ - Pattern that matches web or email addresses in the content. Matched text becomes a link annotation.

  - __^(((http(s)?|ftp):\/\/)|(mailto:)|www.)[^\s\/$.?#].[^\s]*__  - Detect http(s), ftp, mailto, and www. links in page text.
  - __^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}__  - Detect email addresses in page text.


- `url_prefix` (string) __URL Prefix__ - Prepend this prefix to the detected URL or email if it does not already begin with a known scheme (e.g., http, mailto). This is useful for ensuring that URLs are correctly formatted

  - ____  - Do not prepend a URL scheme; keep detected addresses as written.
  - __http://__  - Prepend http:// when creating the link URI.
  - __https://__  - Prepend https:// when creating the link URI.
  - __ftp://__  - Prepend ftp:// when creating the link URI.
  - __file://__  - Prepend file:// when creating the link URI.
  - __mailto:__  - Prepend mailto: when creating the link URI.
  - __tel:__  - Prepend tel: when creating the link URI.
  - __data:__  - Prepend data: when creating the link URI.
  - __ws://__  - Prepend ws:// when creating the link URI.
  - __wss://__  - Prepend wss:// when creating the link URI.


- `url` (string) __URL Address__ - Set the destination URL. If this is set, it overrides the matched text and any prefix added by the URL Prefix

#### example:
```
{
    "name": "create_web_links",
    "params": [
        {
            "name": "url_regex",
            "value": "^(((http(s)?|ftp):\\/\\/)|(mailto:)|www.)[^\\s\\/$.?#].[^\\s]*"
        },
        {
            "name": "url_prefix",
            "value": "tel:"
        },
        {
            "name": "url",
            "value": ""
        }
    ]
}
```
### Delete Annotations

`delete_annot`

Completely remove an annotation from the PDF. Use this action when certain annotation types (e.g., TrapNet) are not permitted in a PDF/UA-compliant document

#### params:

- `annot_types` (annot) __Annotations__ - Which annotation types to delete (annotation-type pattern or a template).

#### example:
```
{
    "name": "delete_annot",
    "params": [
        {
            "name": "annot_types",
            "value": "^TrapNet$"
        }
    ]
}
```
</div>

<div id="md-bookmarks">

## Bookmarks

### Delete Bookmarks

`delete_bookmarks`

Remove all bookmarks from the document outline.

#### example:
```
{
    "name": "delete_bookmarks"
}
```
### Create Bookmarks

`create_bookmarks`

Create bookmarks from the tag tree hierarchy

#### params:

- `tag_1` (tag) __Level 1__ - Level-1 bookmark source: tag-name pattern or a template (typically H1).

- `tag_2` (tag) __Level 2__ - Level-2 bookmark source (typically H2).

- `tag_3` (tag) __Level 3__ - Level-3 bookmark source (typically H3).

- `tag_4` (tag) __Level 4__ - Level-4 bookmark source (typically H4).

- `tag_5` (tag) __Level 5__ - Level-5 bookmark source (typically H5).

- `tag_6` (tag) __Level 6__ - Level-6 bookmark source (typically H6).

- `overwrite` (bool) __Overwrite__ - Replace existing bookmarks if they already exist

#### example:
```
{
    "name": "create_bookmarks",
    "params": [
        {
            "name": "tag_1",
            "value": "^H1$"
        },
        {
            "name": "tag_2",
            "value": "^H2$"
        },
        {
            "name": "tag_3",
            "value": "^H3$"
        },
        {
            "name": "tag_4",
            "value": "^H4$"
        },
        {
            "name": "tag_5",
            "value": "^H5$"
        },
        {
            "name": "tag_6",
            "value": "^H6$"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
</div>

<div id="md-content">

## Content

### Set Content Language

`set_content_language`

Set the natural language on marked content for matched page objects.

#### params:

- `object_types` (object) __Objects__ - Define the objects by the template object_update

- `lang` (lang) __Language__ - BCP 47 tag written as Lang on marked content: updates an existing Lang dict, adds Lang to the outermost property dict on the object, or creates a new Span mark with Lang when no suitable mark exists.

- `overwrite` (bool) __Overwrite__ - Replace the current language if it already exists

#### example:
```
{
    "name": "set_content_language",
    "params": [
        {
            "name": "object_types",
            "value": ".*"
        },
        {
            "name": "lang",
            "value": "en-US"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Remove Content Properties

`remove_content_data`

Clear selected properties (such as Alt, ActualText, Lang, or E) from marked content on matched page objects.

#### params:

- `object_types` (object) __Objects__ - Which page objects are cleaned (object-type pattern or a template).

- `accept_alternate_desc` (bool) __Remove Alternate Description__ - Remove Alt (alternate description) from marked-content property dictionaries.

- `accept_actual_text` (bool) __Remove Actual Text__ - Remove ActualText from marked-content property dictionaries.

- `accept_expansion_text` (bool) __Remove Expansion Text__ - Remove expansion text (E) from marked-content property dictionaries.

- `accept_lang` (bool) __Remove Language__ - Remove Lang from marked-content property dictionaries.

- `name` (string) __Remove Property Name__ - Remove a specific property key from marked-content dictionaries (for example a custom key). Does not remove MCID.

#### example:
```
{
    "name": "remove_content_data",
    "params": [
        {
            "name": "object_types",
            "value": ".*"
        },
        {
            "name": "accept_alternate_desc",
            "value": false
        },
        {
            "name": "accept_actual_text",
            "value": false
        },
        {
            "name": "accept_expansion_text",
            "value": false
        },
        {
            "name": "accept_lang",
            "value": false
        },
        {
            "name": "name",
            "value": ""
        }
    ]
}
```
### Delete Content

`delete_content`

Completely remove a content from the PDF

#### params:

- `object_types` (object) __Objects__ - Define the page content objects to be deleted

#### example:
```
{
    "name": "delete_content",
    "params": [
        {
            "name": "object_types",
            "value": ".*"
        }
    ]
}
```
### Artifact Content

`artifact_content`

Mark matched page content as an artifact so assistive technologies skip it.

#### params:

- `object_types` (object) __Objects__ - Objects filter: matching objects are marked Artifact; non-matching objects are unchanged.

- `artifact_type` (int) __Mark as__ - Mark the content as an artifact, header, or footer

  - __0__  - Classify matched content as a general Artifact.
  - __1__  - Classify matched content as a Pagination Header artifact.
  - __2__  - Classify matched content as a Pagination Footer artifact.


#### example:
```
{
    "name": "artifact_content",
    "params": [
        {
            "name": "object_types",
            "value": {
                "template": {
                    "object_update": [
                        {
                            "query": {
                                "$and": [
                                    {
                                        "$0_mcid": "-1"
                                    },
                                    {
                                        "$0_artifact": "false"
                                    }
                                ],
                                "param": [
                                    "pds_object"
                                ]
                            },
                            "statement": "$if"
                        }
                    ]
                }
            }
        },
        {
            "name": "artifact_type",
            "value": 0
        }
    ]
}
```
### Flatten Form XObjects

`flatten_xobject`

Expand matched Form XObjects into plain page objects on the parent content stream.

#### params:

- `object_types` (object) __XObjects__ - Define the objects by the template object_update

#### example:
```
{
    "name": "flatten_xobject",
    "params": [
        {
            "name": "object_types",
            "value": "^pds_form$"
        }
    ]
}
```
### Fix Content Marks

`remove_content_marks`

Clean up marked content on page objects and resolve conflicts between artifact marking and tagged content. Optionally updates the linked structure tag.

#### params:

- `object_types` (object) __Objects__ - Define the objects by the template object_update

- `flags` (flag) __Cleanup__ - Specify types of marked content to remove

  - __8__  - Remove invalid MCID entries from marked content.
  - __4__  - Remove non-standard custom content marks.
  - __1__  - Remove MCID from the matched marked-content sequence.
  - __2__  - Remove Artifact marking from the matched sequence.


- `content_mode` (string) __Fix conflicted MCIDs__ - Choose whether conflicting artifact and tagged content should remain tagged real content or become an artifact

  - __none__  - Leave this value empty (no selection).
  - __tagged__  - After fixing marks, keep the content tagged when a real structure tag references the MCID. If it does not, remove the MCID and leave the content as an artifact.
  - __artifact__  - After fixing marks, mark the content as an artifact.


- `sync_tag_names` (bool) __Sync content tag names__ - Rename marked content tag names to match the linked structure tag type (for example content mark H1 when the structure tag is P)

#### example:
```
{
    "name": "remove_content_marks",
    "params": [
        {
            "name": "object_types",
            "value": ".*"
        },
        {
            "name": "flags",
            "value": 8
        },
        {
            "name": "content_mode",
            "value": "none"
        },
        {
            "name": "sync_tag_names",
            "value": false
        }
    ]
}
```
### Set Content Color

`set_content_color`

Change the fill and/or stroke color of specified content objects

#### params:

- `object_types` (object) __Objects__ - Define the page objects using the object_update template

- `fill_color` (string) __Fill Color__ - Specify a new fill color: RGB with each component 0-255 (e.g. RGB(127,255,0)), or CMYK with each component 0-100 (percent-like, e.g. CMYK(25,84,50,100)). Leave empty to keep the current color unchanged

- `stroke_color` (string) __Stroke Color__ - Specify a new stroke color: RGB with each component 0-255 (e.g. RGB(127,255,0)), or CMYK with each component 0-100 (percent-like, e.g. CMYK(25,84,50,100)). Leave empty to keep the current color unchanged

#### example:
```
{
    "name": "set_content_color",
    "params": [
        {
            "name": "object_types",
            "value": ".*"
        },
        {
            "name": "fill_color",
            "value": ""
        },
        {
            "name": "stroke_color",
            "value": ""
        }
    ]
}
```
### Split Content

`split_content`

Splits one text object into several so each piece can be tagged separately — for example when several words share a single text run and only part of it should become real content.

#### params:

- `object_types` (object) __Objects__ - Define the page objects using the object_update template

- `index` (int) __Index__ - Specify an index of the substring. Negative value indicates the last character and oposite direction (-1 is the last character, -2 is the second last, etc.)

- `length` (int) __Length__ - Specify the number of character to be included in the substring. 0 indicates all characters from the index to the end/start. It's ignored if text is specified

- `text` (string) __Text__ - Specify the substring of characters (regex) to be included in the substring. Leave empty to ignore

#### example:
```
{
    "name": "split_content",
    "params": [
        {
            "name": "object_types",
            "value": ".*"
        },
        {
            "name": "index",
            "value": "0"
        },
        {
            "name": "length",
            "value": "0"
        },
        {
            "name": "text",
            "value": ""
        }
    ]
}
```
</div>

<div id="md-conversion">

## Conversion

### PDF to HTML

`pdf_to_html`

Convert the PDF to HTML, preserving structure and layout where possible.

#### params:

- `input_pdf` (file_path) __Input PDF__ - Specify the input PDF file path

- `output_html` (file_path) __Ouput HTML__ - Specify the output HTML file

- `html_type` (int) __HTML Layout__ - Choose the HTML layout type

  - __0__ - Original layout
  - __1__ - Responsive layout
  - __2__ - Layout defined by PDF Tags


- `width` (int) __Page Width__ - Page width for HTML layout

- `image_format` (int) __Image Format__ - Format for images generated during HTML export

  - __1__ - PNG
  - __2__ - JPEG


- `image_quality` (int) __JPEG Quality__ - JPEG quality (1-100), used when image format is JPEG

- `template` (template) __Template__ - Load the template from a file as the current template. If the file is empty, the default template will be applied

- `preflight` (bool) __Preflight__ - Preflight the document and merge its preflight values with the current template

- `reader` (bool) __Reading view__ - Accessible reader for people with restricted vision or learning disabilities. Shows the PDF as flowing text with text size, contrast, and reading profiles.

- `derivation_fallback_to_responsive` (bool) __Derivation: fall back when untagged__ - If HTML layout is Derivation and the PDF has no structure-tree content, use responsive HTML instead of empty derivation. Independent of Reading view.

- `flags` (flag) __Conversion Flags__ - Define conversion flags

  - __1__ - Export JavaScript
  - __2__ - Export fonts
  - __4__ - Use default font sizes
  - __8__ - Retain text color
  - __32__ - Inline CSS styles
  - __64__ - Inline JavaScript code
  - __128__ - Embed images within the document
  - __256__ - Embed fonts within the document
  - __512__ - Apply gray padding


#### example:
```
{
    "name": "pdf_to_html"
}
```
### PDF to JSON

`pdf_to_json`

Convert the PDF to JSON for structured content extraction.

#### params:

- `input_pdf` (file_path) __Input PDF__ - Specify the input PDF file path

- `output_json` (file_path) __Output JSON__ - Specify the output JSON file path

- `flags` (flag) __Conversion Flags__ - Specify flags for the extracted content

  - __1__ - Include document metadata
  - __2__ - Include page information
  - __16__ - Extract page content
  - __32__ - Extract document structure tree
  - __64__ - Extract layout recognition
  - __256__ - Include bounding box data
  - __512__ - Include content marks
  - __4096__ - Include text content
  - __8192__ - Include text style
  - __16384__ - Include text state
  - __65536__ - Extract images as base64
  - __131072__ - Extract annotations
  - __262144__ - Extract bookmarks


#### example:
```
{
    "name": "pdf_to_json"
}
```
### PDF to EPUB

`pdf_to_epub`

Convert a tagged PDF to EPUB 3 for e-readers and reflowable reading.

#### params:

- `input_pdf` (file_path) __Input PDF__ - Specify the input PDF file path

- `output_epub` (file_path) __Output EPUB__ - Specify the output EPUB file path

- `image_format` (int) __Image Format__ - Figure image format for EPUB export

  - __1__ - PNG
  - __2__ - JPEG


- `image_quality` (int) __JPEG Quality__ - JPEG quality (1-100), used when image format is JPEG

#### example:
```
{
    "name": "pdf_to_epub"
}
```
### PDF to Markdown

`pdf_to_markdown`

Convert a tagged PDF to Markdown for editing and publishing workflows.

#### params:

- `input_pdf` (file_path) __Input PDF__ - Specify the input PDF file path

- `output_md` (file_path) __Output Markdown__ - Specify the output Markdown file path

- `image_format` (int) __Image Format__ - Figure image format for Markdown export

  - __1__ - PNG
  - __2__ - JPEG


- `image_quality` (int) __JPEG Quality__ - JPEG quality (1-100), used when image format is JPEG

- `flags` (flag) __Conversion Flags__ - Specify flags for Markdown export

  - __1__ - Embed images as base64
  - __2__ - Always emit HTML tables


#### example:
```
{
    "name": "pdf_to_markdown"
}
```
</div>

<div id="md-fonts">

## Fonts

### Fix Fonts

`embed_font`

Embed and fix all fonts used in the document to ensure consistent rendering and reliable text extraction across platforms and assistive technologies.

#### params:

- `embed_font` (bool) __Embed Font__ - Embed fonts if not already embedded

- `add_missing_unicode` (bool) __Fix ToUnicode Mappings__ - Rebuild the ToUnicode CMap for fonts with missing Unicode mappings for used character codes.

- `type0_cid_system_info` (bool) __Type 0 CIDSystemInfo__ - Repair Type 0 font CIDSystemInfo (PDF/UA 31-001–003).

- `type2_cid_to_gid_map` (bool) __Type 2 CIDToGIDMap__ - Repair Type 2 CIDToGIDMap (PDF/UA 31-004–005).

- `cidset` (bool) __CIDSet__ - Rewrite an existing CIDSet so it lists every CID present in the embedded CID font program (PDF/UA 7.21.4.2 test 2). A missing CIDSet is left unchanged.

- `glyph_widths` (bool) __Glyph Widths__ - Fix inconsistent glyph widths (PDF/UA 31-016).

- `notdef_glyph` (bool) __Reference the .notdef glyph__ - Remove .notdef characters from page text (PDF/UA 31-030).

#### example:
```
{
    "name": "embed_font",
    "params": [
        {
            "name": "embed_font",
            "value": false
        },
        {
            "name": "add_missing_unicode",
            "value": true
        },
        {
            "name": "type0_cid_system_info",
            "value": true
        },
        {
            "name": "type2_cid_to_gid_map",
            "value": true
        },
        {
            "name": "cidset",
            "value": true
        },
        {
            "name": "glyph_widths",
            "value": true
        },
        {
            "name": "notdef_glyph",
            "value": true
        }
    ]
}
```
### Set Charcode Unicode Mapping

`set_unicode_for_charcode`

Set or remove Unicode mapping for a charcode, or for all used charcodes when Charcode Number is -1

#### params:

- `font_names` (font) __Fonts__ - Which fonts receive the mapping.

- `charcode` (int) __Charcode Number__ - Charcode to update, or -1 for all unique charcodes used by the font in the document

- `unicode_value` (string) __Unicode Value__ - Unicode for the charcode. Leave empty and enable Overwrite to remove the explicit ToUnicode mapping

- `overwrite` (bool) __Overwrite__ - Replace existing Unicode mappings, or remove them when Unicode Value is empty

#### example:
```
{
    "name": "set_unicode_for_charcode",
    "params": [
        {
            "name": "font_names",
            "value": ".*"
        },
        {
            "name": "charcode",
            "value": 0
        },
        {
            "name": "unicode_value",
            "value": ""
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
</div>

<div id="md-list">

## List

### Fix List Tag

`fix_list_tag`

Fix PDF/UA list structure issues for List (L) and its list items

#### params:

- `tag_names` (tag) __Tags__ - Limits which List tags are processed, using a tag-name pattern (default: list roots named L only).

- `flatten_list` (bool) __Flatten List Structure__ - Convert the list hierarchy (L->Div, LI->Div) to flatten incorrectly formatted lists

- `join_captions` (bool) __Join Captions__ - Merge multiple Caption elements under one list into a single Caption

- `fix_nested` (string) __Fix Invalid Nesting__ - Resolve issues with disallowed tags nested within list

  - __none__  - Keep invalid nested content unchanged
  - __move__  - Move unsupported children out of L and normalize LI children into LBody
  - __artifact__  - Artifact invalid nested content and remove invalid structure nodes


#### example:
```
{
    "name": "fix_list_tag",
    "params": [
        {
            "name": "tag_names",
            "value": "^L$"
        },
        {
            "name": "flatten_list",
            "value": false
        },
        {
            "name": "join_captions",
            "value": false
        },
        {
            "name": "fix_nested",
            "value": "none"
        }
    ]
}
```
### Set List Numbering

`set_list_attribute`

Attributes governing the numbering of lists

#### params:

- `tag_names` (tag) __Tags__ - Which List tags receive the attribute (tag-name pattern or a template).

- `list_numbering` (string) __List Numbering__ - The numbering system used to generate the content of the Lbl (Label) elements in an autonumbered list, or the symbol used to identify each item in an unnumbered list.

  - __None__  - Lbl elements (if present) contain arbitrary text not subject to any numbering scheme
  - __Disc__  - Solid circular bullet
  - __Circle__  - Open circular bullet
  - __Square__  - Solid square bullet
  - __Decimal__  - Decimal arabic numerals (1–9, 10–99, …)
  - __UpperRoman__  - Uppercase roman numerals (I, II, III, IV, …)
  - __LowerRoman__  - Lowercase roman numerals (i, ii, iii, iv, …)
  - __UpperAlpha__  - Uppercase letters (A, B, C, …)
  - __LowerAlpha__  - Lowercase letters (a, b, c, …)


- `overwrite` (bool) __Overwrite__ - Replace the current list numbering attribute if it already exists

#### example:
```
{
    "name": "set_list_attribute",
    "params": [
        {
            "name": "tag_names",
            "value": "^L$"
        },
        {
            "name": "list_numbering",
            "value": "None"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
</div>

<div id="md-metadata">

## Metadata

### Set Document Properties

`set_doc_info`

Set document Info fields such as author, title, subject, keywords, producer, and creator.

#### params:

- `set_author` (bool) __Set Author__ - Enable to write the Author field.

- `author` (string) __Author__ - Author name written to document properties.

- `set_title` (bool) __Set Title__ - Enable to write the Title field.

- `title` (string) __Title__ - Title written to document properties.

- `set_subject` (bool) __Set Subject__ - Enable to write the Subject field.

- `subject` (string) __Subject__ - Subject written to document properties.

- `set_keywords` (bool) __Set Keywords__ - Enable to write the Keywords field.

- `keywords` (string) __Keywords__ - Keywords written to document properties.

- `set_producer` (bool) __Set Producer__ - Enable to write the Producer field.

- `producer` (string) __Producer__ - Producer name written to document properties.

- `set_creator` (bool) __Set Creator__ - Enable to write the Creator field.

- `creator` (string) __Creator__ - Creator name written to document properties.

#### example:
```
{
    "name": "set_doc_info",
    "params": [
        {
            "name": "set_author",
            "value": false
        },
        {
            "name": "author",
            "value": ""
        },
        {
            "name": "set_title",
            "value": false
        },
        {
            "name": "title",
            "value": ""
        },
        {
            "name": "set_subject",
            "value": false
        },
        {
            "name": "subject",
            "value": ""
        },
        {
            "name": "set_keywords",
            "value": false
        },
        {
            "name": "keywords",
            "value": ""
        },
        {
            "name": "set_producer",
            "value": false
        },
        {
            "name": "producer",
            "value": ""
        },
        {
            "name": "set_creator",
            "value": false
        },
        {
            "name": "creator",
            "value": ""
        }
    ]
}
```
### Set Custom Metadata

`set_custom_metadata`

Declare a custom XMP namespace, write a custom property into the document XMP metadata, or both. For example a classification, a project ID, or the TDMRep text and data mining reservation. Add the action several times to set more properties.

#### params:

- `namespace` (string) __Namespace__ - Namespace prefix, for example tdm or acme. Leave empty when Name already contains the prefix (prefix:name).

- `namespace_url` (string) __Namespace URL__ - URL of the namespace, for example http://www.w3.org/ns/tdmrep/. Declares the namespace or replaces its URL. Leave empty when the namespace is already declared in the document metadata.

- `name` (string) __Name__ - Property name, for example reservation, or with the prefix, for example tdm:reservation. Leave empty to only declare the namespace.

- `value` (string) __Value__ - Value of the property. Leave empty to remove the property. When the document PDF/A extension schema defines the property type, the value is written in that type.

#### example:
```
{
    "name": "set_custom_metadata",
    "params": [
        {
            "name": "namespace",
            "value": ""
        },
        {
            "name": "namespace_url",
            "value": ""
        },
        {
            "name": "name",
            "value": ""
        },
        {
            "name": "value",
            "value": ""
        }
    ]
}
```
### Set PDF Version

`set_pdf_version`

Set the PDF file version. Crossing 1.7 and 2.0 always converts structure namespaces and PDF 2.0-only tag types. Optionally convert intra-document destinations to or from structure destinations (/SD). Downgrade from 2.0 to 1.7 is lossy.

#### params:

- `version_number` (int) __PDF Version__ - Choose the PDF version designation

  - __14__  - Set the PDF version to 1.4.
  - __15__  - Set the PDF version to 1.5.
  - __16__  - Set the PDF version to 1.6.
  - __17__  - Set the PDF version to 1.7.
  - __20__  - Set the PDF version to 2.0.


- `convert_structure_dests` (bool) __Convert Structure Destinations__ - When upgrading to PDF 2.0, set /SD on intra-document GoTo and named destinations (recommended for PDF/UA-2). When downgrading below 2.0, remove /SD and restore page destinations.

#### example:
```
{
    "name": "set_pdf_version",
    "params": [
        {
            "name": "version_number",
            "value": 17
        },
        {
            "name": "convert_structure_dests",
            "value": true
        }
    ]
}
```
### Set PDF/UA Standard

`set_pdf_ua_standard`

Declare the document as PDF/UA compliant by writing the standard identifier to metadata.

#### params:

- `part_number` (string) __Part Identifier__ - Specify the part number of the International Standard to which the file conforms

  - ____  - Clear the PDF/UA identifier from XMP metadata.
  - __auto__  - Set PDF/UA-1 or PDF/UA-2 from the document PDF version.
  - __1__  - Write the PDF/UA-1 compliance identifier to XMP.
  - __2__  - Write the PDF/UA-2 compliance identifier to XMP.


- `rev_number` (string) __Rev Number__ - Specify the four-digit year of publication or revision (ignored for part 1)

#### example:
```
{
    "name": "set_pdf_ua_standard",
    "params": [
        {
            "name": "part_number",
            "value": "1"
        },
        {
            "name": "rev_number",
            "value": "2024"
        }
    ]
}
```
### Set MarkInfo and Suspects

`set_suspect_value`

Sets MarkInfo/Marked to true and MarkInfo/Suspects to false

#### example:
```
{
    "name": "set_suspect_value"
}
```
### Fix Optional Content

`fix_oc_name`

Fix the optional content configuration dictionary

#### example:
```
{
    "name": "fix_oc_name"
}
```
### Fix XMP Metadata

`fix_metadata`

Repair, normalize, and optionally reset document XMP metadata for improved compliance and consistency

#### params:

- `reset_metadata` (bool) __Reset Metadata__ - Recreate XMP metadata from scratch by removing all non-essential and custom entries, keeping only the minimal set required for standards compliance

#### example:
```
{
    "name": "fix_metadata",
    "params": [
        {
            "name": "reset_metadata",
            "value": false
        }
    ]
}
```
### Fix Associated File Descriptions

`fix_associated_file_desc`

Ensure every embedded file specification has a non-empty Desc entry (PDF/UA-2 8.14.1).

#### example:
```
{
    "name": "fix_associated_file_desc"
}
```
### Fix Display Document Title

`set_display_doc_title`

Show the document title in the window caption (ViewerPreferences DisplayDocTitle).

#### example:
```
{
    "name": "set_display_doc_title"
}
```
### Set Document Language

`set_language`

Set the default natural language for the document in document metadata.

#### params:

- `lang` (lang) __Language__ - BCP 47 language tag written to document metadata.

- `overwrite` (bool) __Overwrite__ - Replace the current language if it already exists

#### example:
```
{
    "name": "set_language",
    "params": [
        {
            "name": "lang",
            "value": "en-US"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Set Title

`set_title`

Set the document Title in the document properties and enables show-title in the window caption. The title can be custom text, taken from a description tag, or derived from the file name.

#### params:

- `title_type` (int) __Title__ - Define a source for detecting the document title

  - __0__  - Use the custom title string supplied in the action parameters.
  - __1__  - Take the document title from the first tag that matches the Tags filter.
  - __2__  - Derive the document title from the PDF file name.


- `custom_text` (string) __Custom Title__ - Fixed title string when Title is custom text.

- `description_tag` (string) __Use Text from Tag__ - Define the tag type whose content is used for the title text

- `overwrite` (bool) __Overwrite__ - Replace the current title if it already exists

#### example:
```
{
    "name": "set_title",
    "params": [
        {
            "name": "title_type",
            "value": 2
        },
        {
            "name": "custom_text",
            "value": ""
        },
        {
            "name": "description_tag",
            "value": "Caption"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
</div>

<div id="md-pages">

## Pages

### Rotate Page

`rotate_pages`

Rotate matched pages to a fixed angle or by a relative offset.

#### params:

- `split_type` (int) __Select by__ - Choose whether matched pages come from page numbers, page content, or structure tags. Only one filter is used.

  - __0__  - Match each page whose page number matches the Pages pattern.
  - __1__  - Match each page that contains a matching structure tag.
  - __2__  - Match each page that contains a matching page object.


- `page_numbers` (string) __Pages__ - Page-number regex that selects pages. Used when Select by is Pages. 1-based page numbers (every page, even/odd, or a custom pattern).

  - __.*__  - Match every page.
  - __^(\d*[02468])$__  - Match even page numbers (2, 4, 6, …).
  - __^(\d*[13579])$__  - Match odd page numbers (1, 3, 5, …).


- `tag_names` (tag) __Tags__ - Structure tags that select pages. Used when Select by is Tags.

- `object_types` (object) __Objects__ - Page objects that select pages. Used when Select by is Content. Regex matches object type (pds_text, pds_image, …); a template uses object_update. A template can test $page_orientation or $page_rotation.

- `rotation_type` (int) __Rotation Type__ - Set rotation applies the absolute angle; Rotate by angle adds to the current page rotation.

  - __0__  - Set each page’s Rotate entry to the absolute angle below.
  - __1__  - Add the angle below relative to the page’s current Rotate value.


- `rotation_angle` (int) __Rotation Angle__ - Target or delta angle: 0, 90, 180, or 270 degrees.

  - __0__  - Use a page rotation of 0°.
  - __90__  - Use a page rotation of 90°.
  - __180__  - Use a page rotation of 180°.
  - __270__  - Use a page rotation of 270°.


#### example:
```
{
    "name": "rotate_pages",
    "params": [
        {
            "name": "split_type",
            "value": 0
        },
        {
            "name": "page_numbers",
            "value": ".*"
        },
        {
            "name": "tag_names",
            "value": "^H1$"
        },
        {
            "name": "object_types",
            "value": ".*"
        },
        {
            "name": "rotation_type",
            "value": 1
        },
        {
            "name": "rotation_angle",
            "value": 0
        }
    ]
}
```
### Normalize Page Orientation

`fix_page_orientation`

Correct the orientation of selected pages and normalize their transformation matrix and bounding box

#### params:

- `split_type` (int) __Select by__ - Choose whether matched pages come from page numbers, page content, or structure tags. Only one filter is used.

  - __0__  - Match each page whose page number matches the Pages pattern.
  - __1__  - Match each page that contains a matching structure tag.
  - __2__  - Match each page that contains a matching page object.


- `page_numbers` (string) __Pages__ - Page-number regex that selects pages. Used when Select by is Pages. 1-based page numbers (every page, even/odd, or a custom pattern).

  - __.*__  - Match every page.
  - __^(\d*[02468])$__  - Match even page numbers (2, 4, 6, …).
  - __^(\d*[13579])$__  - Match odd page numbers (1, 3, 5, …).


- `tag_names` (tag) __Tags__ - Structure tags that select pages. Used when Select by is Tags.

- `object_types` (object) __Objects__ - Page objects that select pages. Used when Select by is Content. Regex matches object type (pds_text, pds_image, …); a template uses object_update. A template can test $page_orientation or $page_rotation.

#### example:
```
{
    "name": "fix_page_orientation",
    "params": [
        {
            "name": "split_type",
            "value": 0
        },
        {
            "name": "page_numbers",
            "value": ".*"
        },
        {
            "name": "tag_names",
            "value": "^H1$"
        },
        {
            "name": "object_types",
            "value": ".*"
        }
    ]
}
```
### Split Pages

`split_pages`

Split the PDF into multiple files at pages that contain matching content or tags. Each range is saved as name_from-to.pdf.

#### params:

- `base_pdf` (file_path) __Output Path__ - Base path (folder + file name without extension) for the split PDFs. Each part is saved as name_from-to.pdf.

- `split_type` (int) __Split by__ - Choose whether split points come from page numbers, page content, or structure tags. Only one filter is used.

  - __0__  - Start a new file on each page whose page number matches the Pages pattern.
  - __1__  - Start a new file on each page that contains a matching structure tag.
  - __2__  - Start a new file on each page that contains a matching page object.


- `page_numbers` (string) __Pages__ - Page-number regex that marks a split. Used when Split by is Pages. 1-based page numbers (every page, even/odd, or a custom pattern).

  - __.*__  - Match every page.
  - __^(\d*[02468])$__  - Match even page numbers (2, 4, 6, …).
  - __^(\d*[13579])$__  - Match odd page numbers (1, 3, 5, …).


- `tag_names` (tag) __Tags__ - Structure tags that mark a split. Used when Split by is Tags.

- `object_types` (object) __Objects__ - Page objects that mark a split. Used when Split by is Content. Regex matches object type (pds_text, pds_image, …); a template uses object_update.

#### example:
```
{
    "name": "split_pages",
    "params": [
        {
            "name": "base_pdf",
            "value": ""
        },
        {
            "name": "split_type",
            "value": 0
        },
        {
            "name": "page_numbers",
            "value": ".*"
        },
        {
            "name": "tag_names",
            "value": "^H1$"
        },
        {
            "name": "object_types",
            "value": ".*"
        }
    ]
}
```
### Insert Pages

`insert_pages`

Insert pages from one or more PDFs into the current document, keeping structure tags, bookmarks, and annotations when present.

#### params:

- `source_pdf` (file_path) __Source PDF__ - PDF file to insert into the current document. Separate multiple paths with a semicolon (;). Order is preserved. {folder} is the folder of the processed document and {name} its file name without extension; * and ? work in the file name, for example {folder}/attachments/{name}_*.pdf. A macro or pattern which finds no file is skipped. From/To apply only when a single file is given.

- `after` (int) __After page__ - 1-based page number after which pages are inserted. Use 0 to insert before the first page and -1 to append at the end. With multiple source files, only the first file uses this value; the rest append after the previous insert.

- `from` (int) __From page__ - 1-based first page of the source to insert. Used only when Source PDF is a single file. Ignored for a semicolon-separated list (all pages of each file).

- `to` (int) __To page__ - 1-based last page of the source to insert. Use -1 for the last page. Used only when Source PDF is a single file.

- `fix_duplicate_ids` (bool) __Fix duplicate tag IDs__ - When inserting tagged pages, remap structure-element IDs that already exist in the current document and update table Headers that reference them. Off by default because it can slow large merges.

#### example:
```
{
    "name": "insert_pages",
    "params": [
        {
            "name": "source_pdf",
            "value": ""
        },
        {
            "name": "after",
            "value": -1
        },
        {
            "name": "from",
            "value": 1
        },
        {
            "name": "to",
            "value": -1
        },
        {
            "name": "fix_duplicate_ids",
            "value": false
        }
    ]
}
```
</div>

<div id="md-table">

## Table

### Fix Table Tag

`fix_table_tag`

Resolve structural errors in tables to ensure PDF/UA compliance, including span consistency and invalid nesting

#### params:

- `tag_names` (tag) __Tags__ - Which Table tags are processed (tag-name pattern or a template).

- `flatten_table` (bool) __Flatten Table Structure__ - Convert the table hierarchy (Table->Div, TR->Div) to flatten incorrectly formatted tables

- `fix_table_spans` (bool) __Fix Cell Spans__ - Normalize RowSpan and ColSpan attributes to ensure that all rows contain the same number of columns

- `fix_table_headers` (bool) __Add Missing Headers__ - Generate missing header cells to ensure proper table structure

- `fix_nested` (string) __Fix Invalid Nesting__ - Resolve issues with disallowed tags nested within table

  - __none__  - Use the preset “Do not fix”.
  - __move__  - Reparent tags that are not allowed inside Table so the table structure is valid.
  - __artifact__  - Use the preset “Convert invalid nested tags to artifacts”.


#### example:
```
{
    "name": "fix_table_tag",
    "params": [
        {
            "name": "tag_names",
            "value": "^Table$"
        },
        {
            "name": "flatten_table",
            "value": false
        },
        {
            "name": "fix_table_spans",
            "value": false
        },
        {
            "name": "fix_table_headers",
            "value": false
        },
        {
            "name": "fix_nested",
            "value": "none"
        }
    ]
}
```
### Set Table Cells Attributes

`set_table_header`

Converts matched TD/TH cells to header or data cells and sets Scope, RowSpan, and ColSpan table attributes.

#### params:

- `tag_names` (tag) __Tags__ - Which table cells are updated (tag-name pattern or a template).

- `scope` (string) __Scope__ - Specify whether the header cell applies to a row, column, or both

  - __None__  - Leave this value empty (no selection).
  - __Row__  - Associate header cells with the rest of their row (Scope Row).
  - __Column__  - Associate header cells with the rest of their column (Scope Column).
  - __Both__  - Associate header cells with both row and column (Scope Both).


- `row_span` (int) __RowSpan__ - Set the row span for the cell. Use -1 to keep the existing RowSpan

- `col_span` (int) __ColSpan__ - Set the column span for the cell. Use -1 to keep the existing ColSpan

- `tag_name` (string) __Change to__ - Specify a new tag type (TD or TH) for the cell. Leave empty to retain the existing type

- `overwrite` (bool) __Overwrite__ - Replace current properties if they already exist

#### example:
```
{
    "name": "set_table_header",
    "params": [
        {
            "name": "tag_names",
            "value": "^TD$"
        },
        {
            "name": "scope",
            "value": "None"
        },
        {
            "name": "row_span",
            "value": -1
        },
        {
            "name": "col_span",
            "value": -1
        },
        {
            "name": "tag_name",
            "value": "TH"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Set Table Summary

`set_table_summary`

Provide a summary of the table. Only applicable to Table tags

#### params:

- `tag_names` (tag) __Tags__ - Which Table tags receive a summary (tag-name pattern or a template).

- `summary_type` (int) __Summary__ - Define a source for detecting the summary

  - __0__  - Set the table Summary from the custom text parameter.
  - __1__  - Build the table Summary from associated header (TH) cell text.
  - __2__  - Build the Summary or ActualText from related tag content.


- `custom_text` (string) __Custom Summary__ - Enter custom text as the table summary

- `overwrite` (bool) __Overwrite__ - Replace the table summary if it already exists

#### example:
```
{
    "name": "set_table_summary",
    "params": [
        {
            "name": "tag_names",
            "value": "^Table$"
        },
        {
            "name": "summary_type",
            "value": 2
        },
        {
            "name": "custom_text",
            "value": "Summary"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
</div>

<div id="md-tags">

## Tags

### Fix Caption Position

`fix_caption_position`

Move Caption structure children that are neither first nor last to the first (or last) child position (PDF/UA-2 8.2.5.27).

#### params:

- `tag_names` (tag) __Tags__ - Which parent tags are scanned for Caption children (tag-name pattern or a template).

- `tag_pos` (string) __Caption position__ - Where to move a middle Caption: first or last child.

#### example:
```
{
    "name": "fix_caption_position",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "tag_pos",
            "value": "first"
        }
    ]
}
```
### Fix Tag PUA Strings

`fix_tag_pua_strings`

Remove or replace Unicode Private Use Area (PUA) code points in structure-tag strings (Alt, ActualText, E, T) and, on a whole-document run, document Info fields (PDF/UA-2 8.4.3, 8.6).

#### params:

- `tag_names` (tag) __Tags__ - Which tags are scrubbed for Alt, ActualText, E, and T (tag-name pattern or a template).

- `custom_text` (string) __Replacement__ - Text that replaces each PUA code point. Leave empty to strip PUA characters.

#### example:
```
{
    "name": "fix_tag_pua_strings",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "custom_text",
            "value": ""
        }
    ]
}
```
### Fix FENote

`fix_fenote`

Ensure FENote NoteType is Footnote, Endnote, or None; invent citation↔FENote Ref from Link/Reference structure destinations or unique free-text footnote markers; and make citation↔FENote Ref entries bidirectional (PDF/UA-2 8.2.5.14).

#### example:
```
{
    "name": "fix_fenote"
}
```
### Fix TOCI Ref

`fix_toci_ref`

Add a Ref on each TOCI that lacks one, using the structure destination of a Link under that TOCI (PDF/UA-2 8.2.5.8).

#### example:
```
{
    "name": "fix_toci_ref"
}
```
### Fix Formula MathML AF

`fix_formula_mathml_af`

For Formula associated files with MIME application/mathml+xml, set AFRelationship to Supplement and ensure Desc is non-empty; wrap a MathML math element that is not under Formula.

#### params:

- `tag_names` (tag) __Tags__ - Which tags are processed (tag-name pattern or a template).

- `overwrite` (bool) __Overwrite__ - Replace AFRelationship and Desc on MathML associated files even when Supplement and Desc are already set

#### example:
```
{
    "name": "fix_formula_mathml_af",
    "params": [
        {
            "name": "tag_names",
            "value": "^Formula$|^math$"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Apply Standard Tags

`apply_standard_tags`

Changes all non-standard tags to standard tags according to their role mapping

#### params:

- `tag_names` (tag) __Tags__ - Which tags are converted (tag-name pattern or a template).

#### example:
```
{
    "name": "apply_standard_tags",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        }
    ]
}
```
### Set Role Mapping

`set_role_mapping`

Map the name of structure types used in the document to the selected standard structure types

#### params:

- `tag_names` (tag) __Tags__ - Which tag types get a mapping (tag-name pattern or a template).

- `standard_tag_name` (string) __Standard tag type__ - Specify the standard tag name to which the selected tag will be role-mapped

- `overwrite` (bool) __Overwrite__ - Replace the current tag mapping

#### example:
```
{
    "name": "set_role_mapping",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "standard_tag_name",
            "value": "P"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Delete Tags

`delete_tags`

Remove structure tags that match the Tags filter.

#### params:

- `tag_names` (tag) __Tags__ - Which structure tags to remove (tag-name pattern or a template).

- `tag_content` (string) __Content__ - What happens to page content when the tag is deleted: leave it untagged, or mark it as an artifact.

  - __none__  - When deleting tags, leave linked page content untagged.
  - __move__  - When deleting tags, promote nested child tags to the parent.
  - __artifact__  - When deleting tags, artifact the linked page content.


#### example:
```
{
    "name": "delete_tags",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "tag_content",
            "value": "none"
        }
    ]
}
```
### Move Tags

`move_tags`

Move matched child tags out of their parent to another position in the structure tree.

#### params:

- `tag_names` (tag) __Tags__ - Which child tags are moved (tag-name pattern or a template).

- `tag_pos` (string) __Position__ - Define a new position of the tag

  - __move_up__  - Move the matched tag one level up in the structure tree, right after its parent.
  - __move_out_after__  - Move the matched tag one level up in the structure tree, right after its parent. Same as Move tag out of the parent.
  - __move_prev__  - Swap the matched tag with the previous child of the same parent. The first child stays in place.
  - __move_next__  - Swap the matched tag with the next child of the same parent. The last child stays in place.
  - __move_to__  - Move the matched tag to the position given by Index within the same parent.


- `index` (int) __Index__ - 1-based position among all children of the parent (tags, marked content, annotations). An index outside the range leaves the tag where it is.

#### example:
```
{
    "name": "move_tags",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "tag_pos",
            "value": "move_up"
        },
        {
            "name": "index",
            "value": "1"
        }
    ]
}
```
### Merge Tags

`merge_tags`

Join neighbouring structure tags in reading order ($0 above $1): move children into one tag, or wrap both under a new parent

#### params:

- `tag_names` (tag_neighbours) __Tags__ - Regex: both neighbours must match. Template preset: pair rules in tag_neighbours (cross-page, Note chains). Must match Neighbours — regex with Direct neighbours; presets with the corresponding Neighbours type.

- `adjacent_type` (string) __Neighbours__ - How neighbouring tag pairs are found. Empty (Direct neighbours): next tag in the structure tree after Skip tags wrappers are ignored, and page content (text, images) between two tags separates them — use with regex Tags. A tag type: consecutive tags of that type in reading order — use with the matching Tags template preset. Skip tags always apply: matching wrappers (NonStruct, Div, …) are stepped over as if they were not in the tree.

  - ____  - Next tag in the structure tree only (default). Use with regex Tags (e.g. Same headings (H1)).
  - __Note__  - Pair consecutive Note tags in reading order and skip other tag types in between. Use with the Note chains Tags preset.
  - __L__  - Pair consecutive L(List) tags in reading order and skip other tag types in between.
  - __P__  - Pair consecutive P(Paragraph) tags in reading order and skip other tag types in between.
  - __Table__  - Pair consecutive Table tags in reading order and skip other tag types in between.


- `skip_tags` (string) __Skip tags__ - Regular expression of tag types that are stepped over when neighbours are searched. A matching tag is treated as if it was not in the structure tree, so tags wrapped in it are still paired as neighbours. Empty pairs only tags with the same direct parent.

  - __^(Document|Part|Art|Sect|Div|BlockQuote|Caption|TOC|TOCI|Index|NonStruct|Private)$__  - Step over all grouping tags: Document, Part, Art, Sect, Div, BlockQuote, Caption, TOC, TOCI, Index, NonStruct, Private (default).
  - __^(Document|NonStruct|Div)$__  - Step over NonStruct and Div wrappers, keep section and list containers as boundaries.
  - ____  - Do not step over any tag; only tags with the same direct parent are paired.


- `merge_target` (string) __Merge into__ - Where the pair goes: children into First or Second ($0 above $1), or both tags under a New parent

  - __first__  - Move children into the upper tag in reading order; the lower tag is removed (default).
  - __second__  - Move children into the lower tag in reading order; the upper tag is removed.
  - __new__  - Create a new parent (type from Rename to) and move both tags under it as children.


- `tag_name` (string) __Rename to__ - First/Second: rename the surviving tag (empty keeps its type). New tag: type of the new parent (empty = Div).

  - ____  - First/Second: leave the surviving tag type unchanged. New tag: create a Div parent (default).
  - __Div__  - New parent or surviving tag type Div.
  - __P__  - Rename the surviving tag to P(Paragraph), or use P as the new parent type.
  - __L__  - Rename the surviving tag to L(List), or use L as the new parent type.
  - __Table__  - Rename the surviving tag to Table, or use Table as the new parent type.


#### example:
```
{
    "name": "merge_tags",
    "params": [
        {
            "name": "tag_names",
            "value": "^H1$"
        },
        {
            "name": "adjacent_type",
            "value": "L"
        },
        {
            "name": "skip_tags",
            "value": "^(Document|Part|Art|Sect|Div|BlockQuote|Caption|TOC|TOCI|Index|NonStruct|Private)$"
        },
        {
            "name": "merge_target",
            "value": "first"
        },
        {
            "name": "tag_name",
            "value": ""
        }
    ]
}
```
### Rename Tags

`rename_tags`

Rename matched structure tags to a new tag type.

#### params:

- `tag_names` (tag) __Tags__ - Which tags are renamed (tag-name pattern or a template).

- `tag_name` (string) __Replace with__ - New structure type name applied to each match.

#### example:
```
{
    "name": "rename_tags",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "tag_name",
            "value": "P"
        }
    ]
}
```
### Tag Text

`tag_text`

Find text in the structure tree by regular expression and wrap each match in a new structure tag (default Span). Use a custom type such as Span1 to group matches for follow-up actions (language, Alt, ActualText), then role-map to Span.

#### params:

- `tag_names` (tag) __Tags__ - Which structure tags to search under (tag-name pattern or a template).

- `text` (string) __Text__ - ECMAScript regular expression searched in the tag's text. Search is case-insensitive by default. Use \\bWord\\b for a whole word. Leave empty to skip.

- `tag_name` (string) __Tag type__ - Structure type of the new tag created around each match. Default Span. Use a custom type (for example Span1) to group matches for later actions, then map it to Span with Set Role Mapping.

  - __Span__  - Create a Span (standard inline tag).
  - __Span1__  - Create Span1 for grouping; role-map to Span afterward.
  - __Em__  - Create an Em tag.
  - __Strong__  - Create a Strong tag.


#### example:
```
{
    "name": "tag_text",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "text",
            "value": ""
        },
        {
            "name": "tag_name",
            "value": "Span"
        }
    ]
}
```
### Wrap Tags

`wrap_tags`

Insert a new parent tag around each matched structure tag. Multiple matches each get their own parent (not one shared parent).

#### params:

- `tag_names` (tag) __Tags__ - Which tags are wrapped (tag-name pattern or a template).

- `tag_name` (string) __Parent type__ - Structure type of the new parent created around each match. Empty creates a Div parent.

  - __Div__  - Create a Div parent.
  - __Sect__  - Create a Sect parent.
  - __NonStruct__  - Create a NonStruct parent.
  - __Part__  - Create a Part parent.
  - __Art__  - Create an Art parent.


#### example:
```
{
    "name": "wrap_tags",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "tag_name",
            "value": "Div"
        }
    ]
}
```
### Set Tag Language

`set_tag_language`

Set the natural language (Lang) on matched structure tags.

#### params:

- `tag_names` (tag) __Tags__ - Which tags receive Lang (tag-name pattern or a template).

- `lang` (lang) __Language__ - BCP 47 language tag written on the matched tag.

- `overwrite` (bool) __Overwrite__ - Replace the current language if it already exists

#### example:
```
{
    "name": "set_tag_language",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "lang",
            "value": "en-US"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Set Expansion Text

`set_expansion_text`

Set the expansion text (E) on matched structure tags, the full form of an abbreviation or acronym.

#### params:

- `tag_names` (tag) __Tags__ - Which tags receive expansion text (tag-name pattern or a template).

- `custom_text` (string) __Expansion text__ - Full form of the abbreviation or acronym written on the matched tag.

- `overwrite` (bool) __Overwrite__ - Replace the expansion text if it already exists

#### example:
```
{
    "name": "set_expansion_text",
    "params": [
        {
            "name": "tag_names",
            "value": "^Span$"
        },
        {
            "name": "custom_text",
            "value": ""
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Set Tag Title

`set_tag_title`

Set the title (T) on matched structure tags.

#### params:

- `tag_names` (tag) __Tags__ - Which tags receive a title (tag-name pattern or a template).

- `custom_text` (string) __Title__ - Title written on the matched tag.

- `overwrite` (bool) __Overwrite__ - Replace the title if it already exists

#### example:
```
{
    "name": "set_tag_title",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "custom_text",
            "value": ""
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Set Tag ID

`set_tag_id`

Generate a unique ID key for specific tags, such as Note tags required in PDF/UA-1

#### params:

- `tag_names` (tag) __Tags__ - Which tags receive an ID (tag-name pattern or a template).

- `overwrite` (bool) __Overwrite__ - Replace the current tag ID if it already exists

#### example:
```
{
    "name": "set_tag_id",
    "params": [
        {
            "name": "tag_names",
            "value": "^Note$|^TH$"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Set Tag BBox

`set_tag_bbox`

Calculate the bounding box from the tag content and set it in the Layout attributes

#### params:

- `tag_names` (tag) __Tags__ - Which tags receive BBox (tag-name pattern or a template).

- `overwrite` (bool) __Overwrite__ - Replace the current bounding box if it already exists

#### example:
```
{
    "name": "set_tag_bbox",
    "params": [
        {
            "name": "tag_names",
            "value": "^Figure$|^Formula$|^Form$|^Table$"
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Set Alternate Description

`set_alt`

Set an alternative description for the tag. These text alternatives are crucial for accessibility, helping users with vision impairments understand the content

#### params:

- `tag_names` (tag) __Tags__ - Which tags receive Alt (tag-name pattern or a template).

- `alt_type` (int) __Alternative Description__ - Define a source for detecting the alternative text

  - __0__  - Set Alt from the custom alternative text parameter.
  - __1__  - Set Alt or Contents from the nearest matching tag above in reading order.
  - __2__  - Set Alt or Contents from the nearest matching tag below in reading order.
  - __3__  - Set Alt from the tag’s own text content.
  - __4__  - Set Alt from tag text, using annotation Contents when present.


- `custom_text` (string) __Custom Alternative__ - Enter custom text for the alternative description

- `description_tag` (string) __Use Text from Tag__ - Tag types, pipe-separated (e.g. P|H1|Lbl). Leave empty to use the first tag with text regardless of type. Otherwise use text from the first matching tag for the alternative description.

- `overwrite` (bool) __Overwrite__ - Replace the alternative description if it already exists

#### example:
```
{
    "name": "set_alt",
    "params": [
        {
            "name": "tag_names",
            "value": "^Figure$|^Formula$"
        },
        {
            "name": "alt_type",
            "value": 4
        },
        {
            "name": "custom_text",
            "value": "Decorative"
        },
        {
            "name": "description_tag",
            "value": ""
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Set Actual Text

`set_actual`

Set a replacement text for the content, providing an equivalent text representation

#### params:

- `tag_names` (tag) __Tags__ - Which tags receive ActualText (tag-name pattern or a template).

- `actual_type` (int) __Actual Text__ - Define a source for detecting the replacement text

  - __0__  - Set ActualText from the custom text parameter.
  - __1__  - Build the Summary or ActualText from related tag content.


- `custom_text` (string) __Custom__ - Enter custom actual text as the replacement text

- `overwrite` (bool) __Overwrite__ - Replace the actual text if it already exists

#### example:
```
{
    "name": "set_actual",
    "params": [
        {
            "name": "tag_names",
            "value": "^Span$"
        },
        {
            "name": "actual_type",
            "value": 0
        },
        {
            "name": "custom_text",
            "value": ""
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Fix Placement

`fix_placement`

Fix incorrect placement attributes for specified tags

#### params:

- `tag_names` (tag) __Tags__ - Which tags are updated (tag-name pattern or a template).

#### example:
```
{
    "name": "fix_placement",
    "params": [
        {
            "name": "tag_names",
            "value": "^Figure$|^Formula$|^Form$|^Note$"
        }
    ]
}
```
### Fix Document Tag

`fix_document_tag`

Ensures a single top-level Document tag wraps all structure-tree children, as required for PDF 1.7.

#### example:
```
{
    "name": "fix_document_tag"
}
```
### Fix Link Tag

`fix_link_tag`

Repair Link tags with GoTo link annotations: cleans link text, finds the destination on the target page, and updates the view destination (XYZ fit with zoom and padding). Optionally sets the structure destination (/SD) on PDF 2.0+.

#### params:

- `tag_names` (tag) __Tags__ - Define the link tags by the template tag_update

- `zoom` (float) __Destination Zoom__ - The zoom factor to set for the destination. If zero, use the predefined value to indicate a NULL zoom factor

- `bbox_padding_x` (float) __Left Padding__ - Adjust horizontal padding (X axis) for the left edge of the destination

- `bbox_padding_y_top` (float) __Top Padding__ - Adjust vertical padding (Y axis) for the top edge of the destination

- `overwrite` (bool) __Overwrite__ - Replace the current destination if it already exists

- `set_structure_dest` (bool) __Set Structure Destination__ - On PDF 2.0+, set /SD on the Link GoTo to the structure element nearest the view destination (recommended for PDF/UA-2)

#### example:
```
{
    "name": "fix_link_tag",
    "params": [
        {
            "name": "tag_names",
            "value": "^Link$"
        },
        {
            "name": "zoom",
            "value": 0
        },
        {
            "name": "bbox_padding_x",
            "value": 4
        },
        {
            "name": "bbox_padding_y_top",
            "value": 4
        },
        {
            "name": "overwrite",
            "value": false
        },
        {
            "name": "set_structure_dest",
            "value": true
        }
    ]
}
```
### Remove Tag Properties

`remove_tag_data`

Clear selected properties (such as Alt, ActualText, Lang, or ID) from matched tags.

#### params:

- `tag_names` (tag) __Tags__ - Which tags are cleaned (tag-name pattern or a template).

- `accept_alternate_desc` (bool) __Remove Alternate Description__ - Remove Alt (alternate description).

- `accept_actual_text` (bool) __Remove Actual Text__ - Remove Replacement Text, ActualText key

- `accept_expansion_text` (bool) __Remove Expansion Text__ - Remove expansion text (E) from matched tags.

- `accept_id` (bool) __Remove ID__ - Remove the ID from matched tags.

- `accept_lang` (bool) __Remove Language__ - Remove the language (Lang) from matched tags.

- `accept_title` (bool) __Remove Title__ - Remove the title (T) from matched tags.

- `owner` (tag_attribute_owner) __Remove Attribute Owner__ - Remove attributes for this owner (O). Standard owners come from the PDF grammar; you can also type a custom owner. If Name is empty, all attributes for the owner are removed.

- `name` (tag_attribute_name) __Remove Attribute Name__ - Remove a specific attribute by name. For example Headers from the previously defined Attribute Owner

#### example:
```
{
    "name": "remove_tag_data",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "accept_alternate_desc",
            "value": false
        },
        {
            "name": "accept_actual_text",
            "value": false
        },
        {
            "name": "accept_expansion_text",
            "value": false
        },
        {
            "name": "accept_id",
            "value": false
        },
        {
            "name": "accept_lang",
            "value": false
        },
        {
            "name": "accept_title",
            "value": false
        },
        {
            "name": "owner",
            "value": ""
        },
        {
            "name": "name",
            "value": ""
        }
    ]
}
```
### Set Tag Attributes

`set_structure_attribute`

Set standard structure attributes for tags. Each attribute object has an owner (Layout, Table, Artifact, export formats, …).

#### params:

- `tag_names` (tag) __Tags__ - Which tags receive the attribute (tag-name pattern or a template).

- `owner` (tag_attribute_owner) __Owner__ - Attribute owner (O entry). Standard owners come from the PDF grammar; on PDF 2.0 you can also use ARIA-1.1, CSS-2, or HTML-5.00.

- `name` (tag_attribute_name) __Name__ - Attribute key within the owner dictionary.

- `value_type` (tag_attribute_type) __Value Type__ - Value type: string, name, number, array, or bool (element types for array inferred from the value syntax).

  - __string__  - Store the attribute value as a PDF string.
  - __name__  - Store the attribute value as a PDF name.
  - __array__  - Store the attribute value as a PDF array. Parse numbers, quoted strings, and /Names from the Value field. Optional outer [ ] around the list is accepted.
  - __number__  - Store the attribute value as a PDF number.
  - __bool__  - Store the attribute value as a PDF boolean (true or false).


- `value` (tag_attribute_value) __Value__ - Attribute value. For array type use comma-separated items: 0,0,100,200 or [10,20,150,200] or "id1","id2" or /Solid,/Dashed. For bool use true or false.

- `overwrite` (bool) __Overwrite__ - Replace the current attribute if it already exists

#### example:
```
{
    "name": "set_structure_attribute",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "owner",
            "value": ""
        },
        {
            "name": "name",
            "value": ""
        },
        {
            "name": "value_type",
            "value": "string"
        },
        {
            "name": "value",
            "value": ""
        },
        {
            "name": "overwrite",
            "value": false
        }
    ]
}
```
### Fix Spaces

`fix_structure_spaces`

Add missing or resolve duplicate white spaces within a structure element

#### params:

- `tag_names` (tag) __Tags__ - Which structure tags to process (tag-name pattern or a template).

- `add_missing_spaces` (bool) __Add Missing Spaces__ - Identify words in the structure and add missing spaces

- `remove_unnecessary_spaces` (bool) __Remove Unnecessary Spaces__ - Remove duplicate spaces after words and leading or trailing whitespace at tag boundaries

- `artifact_unnecessary_spaces` (bool) __Artifact Unnecessary Spaces__ - Mark duplicate spaces as artifacts

- `inline_space_tags` (string) __Inline Space Tags__ - Pipe-separated inline structure types (Span, Link, Em, …) that keep or receive a word separator at boundaries with neighboring content in the same parent /K array. Empty disables inline boundary handling.

#### example:
```
{
    "name": "fix_structure_spaces",
    "params": [
        {
            "name": "tag_names",
            "value": ".*"
        },
        {
            "name": "add_missing_spaces",
            "value": true
        },
        {
            "name": "remove_unnecessary_spaces",
            "value": false
        },
        {
            "name": "artifact_unnecessary_spaces",
            "value": true
        },
        {
            "name": "inline_space_tags",
            "value": "Span|Quote|Note|Reference|BibEntry|Code|Link|Annot|Ruby|Warichu|Em|Strong|Form"
        }
    ]
}
```
</div>

