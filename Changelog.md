### Overview
* Fixed typo, which affected new todo addition.
* Fixed possible duplication of IDs.
* New [tests](https://github.com/iamjawad/oc-todo-app/wiki/Testing) added.
* Performed [performance analysis](https://github.com/iamjawad/oc-todo-app/wiki/Performance-Analysis).
* [Technical documentation](https://github.com/iamjawad/oc-todo-app/wiki/Getting-Started) added.

### [Typo Bug](https://github.com/iamjawad/oc-todo-app/commit/877949b2ed29d525f18b4c41b7be5510ddd419df)
Misspelled function "adddItem" in js/controller.js line # 95 replaced with "addItem"

### [Possible IDs Duplication Bug](https://github.com/iamjawad/oc-todo-app/commit/853552ce94cf37bc23141e1f1a109d7f7b5bedd7)
Added a check after generating an id with previous todos in js/store.js line # 87

### New Tests Added
* should show entries on start-up
* should show active entries
* should show completed entries
* should highlight "All" filter by default
* should highlight "Active" filter when switching to active view
* should toggle all todos to completed
* should update the view
* should add a new todo to the model
* should remove an entry from the model