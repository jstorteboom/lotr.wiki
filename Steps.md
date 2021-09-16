# Step 1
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
	5. Remove lotr-books-e2e from angular.json
	6. Remove lotr-books-e2e from nx.json
	7. nx add @ng-bootstrap/ng-bootstrap
	8. nx serve lotr-books
		a. Replace app.component.html with new html
		b. Clear app.component.scss
	9. nx g component components/BookList --project lotr-books --skipTests
		a. Implement book-list.component.ts
		b. Replace book-list.component.html with new html
	10. nx g class models/BookListItem --project lotr-books --skipTests --type model
	11. nx g class models/ApiResult --project lotr-books --skipTests --type model
		a. Implement models with properties from the api-result (tip: jston2js)
	12. nx g service services/BookService --project=lotr-books --skipTests
		a. Implement book.service.ts
		b. Import HttpClientModule in app.module.ts
		   import { HttpClientModule } from '@angular/common/http';

# Step 2
### Output is a app with routing and a menu

	1. nx g component components/Dashboard --project lotr-books --skipTests
	2. Change app.component.html to use the dashboard by default
	3. nx g component components/Menu --project lotr-books --skipTests
		a. Use the menu-components in app.component.ts
		b. Implement menu.component.html/ts
	4. nx g class models/MenuItem --project lotr-books --skipTests --type model
		a. Implement the menu-item.model.ts
	5. Add index.ts to the models-folder and export all models
	6. Add index.ts to the components-folder and export all components
	7. Add app.routes.ts to the app-folder and add routes
	8. Update app.module.ts to use the routes
	9. Update app.component.html to show the routed components

# Step 3
### Output is a app with (fake) authentication

	1. nx g component components/Header --skipTests
		a. Implement the header.component.ts
		b. Use header component in app.component.html
		c. Change app.component.scss
	2. nx g component components/UserInfo --skipTests
		a. Implement user-info.component.ts
		b. Use userinfo component in header.component.ts
	3. nx g service services/UserContext --skipTests
		a. Add index.ts to the services-folder and export all services
		b. Implement user-context-service.ts
	4. nx g class models/UserInfo --type model --skipTests
		a. Implement user-info.model.ts
		b. Add user-info.model to models/indext.ts
	5. Change user.component.ts|html to use the newly created service
	6. nx g service services/Authentication --skipTests
		a. Add to services/index.ts
		b. Implement authentication.service.ts
		c. Use the service in user-info.compoment.ts
		d. Use the service in user-context.service.ts

# Step 4
### Output is an app menu that take into account authentication
See the commits


# Step 5
### Output is an app menu that take into account authentication
	
	1. nx g guard guards/SignIn --implements=CanActivate --skipTests
		a. Implement sign-in.guard.ts
		b. Use SignInGuard in app.routes.ts on the books-route

		   
# Step 6
### Output is an app that takes the api-key from the signed in user

	1. Move the apiKey from book.service.ts to user-context.service.ts
	2. Change user-context.service implementation.
	3. Use UserContextService in book.service to fetch the api-key.


# Step 7
### Output is an that uses an interceptor to add the api bearer token

	1. nx g class interceptors/BearerInterceptor --type=interceptor --skipTests
		a. Implement the interceptor
	2. Add the BearerInterceptor to the providers in app.module.ts
	3. Remove the headers from services/book.service.ts


# Step 8
### Output is an app menu that takes the API url from a SettingsService
	1. nx g service services/Settings --skipTests
		a. Implement the settings service
	2. Add init for the settings-service in the providers array in app.module.ts
	3. Use the settings service in book.service.ts to get the api url


# Step 9
### Output is an app with an additional lazy loaded module.
	1. nx g module modules/Character --routing
	2. Update app.routes, add new character path.
	3. nx g component modules/character/components/CharacterList --skipTests 
	4. Add index.ts to modules/character/components folder and export component.
	5. Update character-routing.module.ts to add a path to the character list component.
	6. Update menu.component.ts to add a link to character
	7. nx g service modules/character/services/Character --skipTestsAdd 
	8. index.ts to modules/character/services and export services
	9. nx g class modules/character/models/CharacterListItem --skipTests --type=model
	10. Add index.ts to modules/character/models and export models
	11. Implement character-list.component.ts/html


# Step 10
### Output is an app where lazy loaded module changes the menu
	1. nx g service services/Menu --skipTests
		a. Add this to index.ts
		b. Implement the service
		c. Use the service in menu.component.ts
	2. nx g component modules/character/components/CharacterDetail --skipTests
		a. Implement character-detail.component.ts/html
		b. Update character.service.ts
		c. Update character-routing.module.ts
		d. Update character.module.ts


# Step 11
### Output is a blank second app
	1. ng g @nrwl/angular:application --name=lotr-movies --port=4201 --routing --skipTests
		a. Remove lotr-movies-e2e from angular.json and nx.json
		b. Remove lotr-movies-e2e from the app-folder
		c. Add serve.options to the angular.json under lotr-movies

# Step 12
### Output is the first and second app sharing most base-logic from libraries

	Generate a core-lib to hold shared core logic
	1. nx generate @nrwl/angular:library --name=Lib --directory=Core --importPath=@lens/core/lib
		a. We move Common, Router ans HttpClientModule out of app.module and into CoreLib
	2. nx g class models/AppConfigurator --type model --skipTests --project=core-lib
		a. Add index to the models folder and export the models.
	3. nx g component components/Dashboard --project=lotr-movies --skipTests
	4. Copy index.html from books to movies
	5. Copy over styles.scss from books to movies
	6. Copy over app.component.html/scss (comment out the <lotr-….> directives)
	
	Generate a core-app to hold base app logic
	7. nx generate @nrwl/angular:library --name=App --directory=Core --importPath=@lens/core/app
	8. nx g component components/App --project=core-app --skipTests
	9. Remove app.component from app-projects in favour of CoreApp app.component
	
	Generate a ui-lib and ui-lib-app to hold styling and layout
	10. nx generate @nrwl/angular:library --name=Bootstrap --directory=UI --importPath=@lens/ui/bootstrap
	11. nx generate @nrwl/angular:library --name=BootstrapApp --directory=UI --importPath=@lens/ui/bootstrap/app
	12. Copy over the header.component to the ui-bootstrap library
	13. Copy over the user-info.component to the ui-bootstrap library
	14. Copy over the menu.component to the ui-bootstrap library
	15. Copy over the non-business models, services and guards to the core-lib library
	16. nx g component components/FullLayout --project=ui-bootstrap --skipTests
	*17*. Next there is lots of moving general components around from the lotr-books to libraries and fixing references. The end result is a structure as proposed with really light-weight apps that focus on business functionality instead of infrastructure.
	18. Refactor lotr-movies to use the same light-weight startup.