## Welcome to the wikitest wiki!


[**Ibexa blog**](https://www.ibexa.co/blog)

	ezplatform:
	    systezplatform:
	    system:
		site_group:
		    pagelayout: '@ezdesign/pagelayout.html.twig'
		    content_view:
		        full:
		            article:
		                template: '@ezdesign/full/article.html.twig'
		                match:
		                    Identifier\ContentType: article
		            blog_post:
		                template: '@ezdesign/full/blog_post.html.twig'
		                controller: App\Controller\BlogController::showBlogPostAction
		                match:
		                    Identifier\ContentType: [blog_post]
		            terms:
		                template: '@ezdesign/full/terms_and_conditions.html.twig'
		                match:
		                    Id\Content: 144
		        line:
		            article:
		                template: '@ezdesign/line/article.html.twig'
		                match:
		                    Identifier\ContentType: [article]em:
		site_group:
		    pagelayout: '@ezdesign/pagelayout.html.twig'
		    content_view:
		        full:
		            article:
		                template: '@ezdesign/full/article.html.twig'
		                match:
		                    Identifier\ContentType: article
		            blog_post:
		                template: '@ezdesign/full/blog_post.html.twig'
		                controller: App\Controller\BlogController::showBlogPostAction
		                match:
		                    Identifier\ContentType: [blog_post]
		            terms:
		                template: '@ezdesign/full/terms_and_conditions.html.twig'
		                match:
		                    Id\Content: 144
		        line:
		            article:
		                template: '@ezdesign/line/article.html.twig'
		                match:
		                    Identifier\ContentType: [article]