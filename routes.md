### MVC routes

imho.kg/ || imho.kg/main

imho.kg/sign_in	    `&nbsp;&nbsp;&nbsp;&nbsp;`   #device login

imho.kg/sign_out    `&nbsp;&nbsp;&nbsp;&nbsp;`   #device logout

imho.kg/sign_up	    `&nbsp;&nbsp;&nbsp;&nbsp;`   #sign_up



get imho.kg/categoty/:id				#page_number , as category_path    #Категории компаний

get imho.kg/votes/add						#добавление отзыва



### AJAX

get imho.kg/ajax_get_negative_posts			#Отрицательные отзывы {Главная страница}

get imho.kg/ajax_get_positive_posts			#Позитивные отзывы {Главная страница}

get imho.kg/ajax_get_company_existance			#На форме добавления поста

post imho.kg/ajax_post_add_rating						#Для добавления звездочек
