### Uploads
- `MX_UPLOADS_PATH` — Absolute path to uploads directory,
    
### Upload types

Used in uploader form.

- `MX_UPLOAD_TYPE_IMAGE` — 'Image'
- `MX_UPLOAD_TYPE_AUDIO` — 'Audio'
- `MX_UPLOAD_TYPE_VIDEO` — 'Video'
- `MX_UPLOAD_TYPE_DOCUMENT` — 'Generic File'

```
@include('mconsole::forms.upload', [
    'type' => MX_UPLOAD_TYPE_IMAGE,
    'multiple' => false,
    'group' => 'cover',
    'preset' => 'news',
    'id' => isset($item) ? $item->id : null,
    'model' => 'Milax\Mconsole\News\Models\News',
])
```

### Modules
- `MODULESEARCH` — 'Mconsole'
- `BOOTSTRAPFILE` — 'bootstrap.php'

### Forms

Used in in `mconsole::forms.select` view as translated options.

- `MX_SELECT_STATE` — 'Enabled or Disabled'
- `MX_SELECT_YESNO` — 'Yes or No'
- `MX_SELECT_SHOW` — 'Show or Hide'

```
@include('mconsole::forms.select', [
    'label' => 'Foo',
    'name' => 'bar',
    'type' => MX_SELECT_STATE,
])
```