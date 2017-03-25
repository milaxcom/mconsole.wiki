## Mconsole 0.5

### HTTP
- Requests inherits from `Illuminate\Foundation\Http\FormRequest`, instead of `App\Http\Requests\Request`
- Controllers have to call `$this->redirect()` manually in `store`, `update` and `destroy` methods

### Models
- Upload types constants now have struct `MconsoleUploadType`
  - `MconsoleUploadType::Image`
  - `MconsoleUploadType::Document`
  - `MconsoleUploadType::Audio`
  - `MconsoleUploadType::Video`