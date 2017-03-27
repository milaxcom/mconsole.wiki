## Mconsole 0.5

### HTTP
- Requests inherits from `Illuminate\Foundation\Http\FormRequest`, instead of `App\Http\Requests\Request`
- Controllers have to call `$this->redirect()` manually in `store`, `update` and `destroy` methods
- Module controllers must inherit from `Milax\Mconsole\Http\Controllers\ModuleController` and required to call `parent::__construct()` method

### Other
- Upload types constants replaced by struct `MconsoleUploadType` (see [Structs](Structs#mconsoleuploadtype))
- Forms select values constants replaced by struct `MconsoleFormSelectType` (see [Structs](Structs#mconsoleformselecttype))