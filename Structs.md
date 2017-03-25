## MconsoleFormSelectType

Used to append various pre-defined select values

```blade
@include('mconsole::forms.select', [
    'type' => MconsoleFormSelectType::YesNo,
    ...
])
```

| usage    | description              |
|---------|--------------------------|
| `MconsoleFormSelectType::OnOff` | Shows Enabled / Disabled |
| `MconsoleFormSelectType::YesNo` | Shows Yes / No           |

## MconsoleUploadType

Used to declare upload type

```blade
@include('mconsole::forms.upload', [
    'type' => MconsoleUploadType::Image,
    ...
])
```

| usage       | description    |
|------------|----------------|
| `MconsoleUploadType::Image`    | Image types    |
| `MconsoleUploadType::Document` | Document types |
| `MconsoleUploadType::Audio`    | Audio types    |
| `MconsoleUploadType::Video`    | Video types    |