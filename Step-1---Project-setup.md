### Output is a clean workspace with a basic app that does an api-call and shows a list

	1. `npx create-nx-workspace`
		a. Ort: lotr
		b. Workspace: angular
		c. Application name: lotr-books
		d. Default style: scss
		e. Nx Cloud: no
	2. `cd lotr`
	3. `code .`
	4. `rm .\apps\lotr-books-e2e\`
	5. Remove lotr-books-e2e from angular.json
	6. Remove lotr-books-e2e from nx.json
	7. `nx add @ng-bootstrap/ng-bootstrap`
	8. `nx serve lotr-books`
		a. Replace app.component.html with new html
		b. Clear app.component.scss
	9. `nx g component components/BookList --project lotr-books --skipTests`
		a. Implement book-list.component.ts
		b. Replace book-list.component.html with new html
	10. `nx g class models/BookListItem --project lotr-books --skipTests --type model`
	11. `nx g class models/ApiResult --project lotr-books --skipTests --type model`
		a. Implement models with properties from the api-result (tip: jston2js)
	12. `nx g service services/BookService --project=lotr-books --skipTests`
		a. Implement book.service.ts
		b. Import HttpClientModule in app.module.ts
import { HttpClientModule } from '@angular/common/http';