# AI

## Prompt 1
### Prompt Message
Проаналізуй написаний spec.md та порекомендуй, які правки потрібно зробити, або чим можна доповнити. <br>

### Todo
- Update definition of `Artist Profile Interface` and `Artist Controller`. Not all cases covered
- Define provided and required interfaces for API components. Now defined only for services
- Review `Session Controller` and `Playback Controller` definitions

### Changes
Commit: https://github.com/Na3aR5/Music-Service/commit/bd8d45433a9a7cc06525ae0b288723c63c5a3141

## Prompt 2
### Prompt Message
Згенеруй діаграму компонентів на основі прописаного spec.md.

### Result
Generated component diagram: https://github.com/Na3aR5/Music-Service/commit/566f9fab5288299bd9c628d7daabc7f909bb809c

## Prompt 3
### Prompt Message
Проаналізуй виправлений spec.md та audit.md. Якщо є якісь описки, невідповідності або неоднозначності - скажи. <br>

### Result
- Services and repositories definitions were rewritten for better understanding
- Updated component interface table
- Updated dependency table in `audit.md`

## Prompt 4
### Prompt Message
Згенеруй діаграму компонентів на основі зроблених виправлень та додавши порти на межі системи.

### Result
- Generated `component_diagram.md`.
- Added back IAudioStream to be consistent with the diagram.
- Added acceptance criteria in `audit.md`
