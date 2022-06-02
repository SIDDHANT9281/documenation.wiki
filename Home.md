

## **Application Folder  Structures:**

	

  

 

**corner-store**
	
	

 - [ ] Address_info.     

		admin.py
		api.py
		apps.py
		choices.py
		filters.py
		models.py
		serializers.py
	


 - [ ] Base            
		
		api
			mixins.py
			pagination.py
			routers.py
			schemas.py
		templatetags
			urls_extra.py
		utils
			urls.py
		admin.py
		context_processors.py
		exceptions.py
		models.py
		renderers.py
		response.py
		serializers.py
		services.py
		views.py
	
	

 - [ ] calendar_events

		tests
			factories.py
			test_signals.py
		admin.py
		api.py
		apps.py
		choices.py
		filters.py
		models.py
		serializers.py
		signals.py
	


 - [ ] cart

		tests
		admin.py
		api_urls.py
		api.py
		apps.py
		models.py
		serializers.py
		services.py
		tests.py
	
	

 - [ ] clinical

		tests
			admin.py
			api.py
			apps.py
			filters.py
			models.py
			serializers.py
	


 - [ ] encounters

		admin.py
		api.py
		apps.py
		filters.py
		models.py
		serializers.py
	


 - [ ] entities

		tests
			factories.py
			test_api.py
			test_signals.py
		admin.py
		api.py
		apps.py
		choices.py
		filters.py
		models.py
		serializers.py
		signals.py
	
	Events_directory

 - [ ] events_directory

		admin.py
		api.py
		apps.py
		choices.py
		filters.py
		models.py
		serializers.py
	
 - [ ] libraries

		tests
			factories.py
			test_api.py
			test_models.py
			test_signals.py
		admin.py
		api_urls.py
		api.py
		apps.py
		choices.py
		filters.py
		models.py
		serializers.py
		services.py
		signals.py
		variables.py
	

 - [ ] locale


 - [ ] medical_profile

		tests
		admin.py
		api.py
		apps.py
		choices.py
		filters.py
		models.py
		serializers.py
	


 - [ ] octobat_taxes

		admin.py
		models.py
		services.py
	


 - [ ] offers_and_discount

		admin.py
		apps.py
		choices.py
		models.py
		tests.py
		views.py
	

 - [ ] payment

		admin.py
		api_urls.py
		api.py
		apps.py
		choices.py
		models.py
		serializers.py
		services.py
		tests.py
	


 - [ ] paymentgateway_stripe

		api.py
		models.py
		services.py
	
	

 - [ ] product_directory

		tests
			factories.py
			test_api.py
			test_signals.py
		admin.py
		api.py
		apps.py
		filters.py
		models.py
		serializers.py
		signals.py
	

 - [ ] providers

		tests
			factories.py
			test_api.py
			test_scripts.py
		admin.py
		api.py
		apps.py
		choices.py
		filters.py
		models.py
		serializers.py
		signals.py
	

 - [ ] purchase_journey

		models
			common.py
			products.py
			services.py
		tests
			factories.py
			test_models.py
			test_scripts.py
		admin.py
		api_urls.py
		api.py
		apps.py
		choices.py
		serializers.py
		services.py
		signals.py
		tests.py
	
	Questionnaire

 - [ ] questionnaire

		admin.py
		api.py
		apps.py
		models.py
		serializers.py

 - [ ] service_directory

		tests
			factories.py
			test_api.py
			test_signals.py
		admin.py
		api.py
		apps.py
		choices.py
		filters.py
		models.py
		serializers.py
		services.py
		signals.py
	

 - [ ] sessions_directory

		admin.py
		api_urls.py
		api.py
		models.py
		serializers.py

 - [ ] shipstation

		choices.py
		models.py
		services.py


 - [ ] static

		css
			main.css
			normalize.css
		js
			main.js
	
 - [ ] taxonomies

		admin.py
		api.py
		apps.py
		models.py
		serializers.py
	

 - [ ] templates



 - [ ] users

		auth
			api.py
			backends.py
			models.py
			serializers.py
			services.py
			tokens.py
			utils.py
		tests
			factories.py
			test_models.py
			test_scripts.py
		admin.py
		api.py
		apps.py
		choices.py
		models.py
		serializers.py
		services.py
		signals.py
	
	admin.mixins.py
	api_urls.py
	celery.py
	filters.py
	mixins.py
	permissions.py
	scripts.py
	urls.py




## NOVO Backend

**About**

The application uses Python3.7 as its core programming language and Django's REST API as the Framework. It's using PostgreSQL as the main database and Redis/Celery for caching.

Django REST framework is a powerful and flexible toolkit for building Web APIs. It includes the default object-relational mapping layer (ORM) that can be used to interact with applications data from the various relational databases; in this project: PostgresSQL. PostgresSQL is a powerful, open-source object-relational database system that has a strong reputation for reliability, feature robustness, and performance.


List of all back-end stacks being used:
1. REST API Django REST Framework 
	1. Django
	2. Python
2. PostgresSQL
3. Django-Redis
4. Celery


**Versions**

* django restframework==
* celery
* django==
* python==
* django-redis==






**Configuration**

Setup the project's back-end (locally)

First, enable PostgreSQL and then run the server



## Deploying Project

The deployment is managed via  Travis, but for the first time you"ll need to set the configuration values on each of the servers.

## How to release corner-store

Execute the following commands:
	
	git checkout master
	make test
	bump2version patch  # 'patch' can be replaced with 'minor' or 'major'
	git push origin master
	git push origin master --tags
	git checkout qa
	git rebase master
	git push origin qa



