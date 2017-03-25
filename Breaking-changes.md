# 0.5

HTTP
- Requests inherits from `Illuminate\Foundation\Http\FormRequest`, instead of `App\Http\Requests\Request`
- Controllers have to call `$this->redirect()` manually in `store`, `update` and `destroy` methods