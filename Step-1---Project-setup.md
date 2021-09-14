### Output is a clean workspace with a basic app that does an api-call and shows a list

	1. npx create-nx-workspace
		a. Ort: lotr
		b. Workspace: angular
		c. Application name: lotr-books
		d. Default style: scss
		e. Nx Cloud: no
	2. cd lotr
	3. code .
	4. rm .\apps\lotr-books-e2e\
	5. _Remove lotr-books-e2e from angular.json_
	6. _Remove lotr-books-e2e from nx.json_
	7. nx add @ng-bootstrap/ng-bootstrap
	8. nx serve lotr-books
		_a. Replace app.component.html with new html_
		_b. Clear app.component.scss_
	9. nx g component components/BookList --project lotr-books --skipTests
		_a. Implement book-list.component.ts_
		_b. Replace book-list.component.html with new html_
	10. nx g class models/BookListItem --project lotr-books --skipTests --type model
	11. nx g class models/ApiResult --project lotr-books --skipTests --type model
		_a. Implement models with properties from the api-result (tip: jston2js)_
	12. nx g service services/BookService --project=lotr-books --skipTests
		_a. Implement book.service.ts_
		_b. Import HttpClientModule in app.module.ts_
import { HttpClientModule } from '@angular/common/http';