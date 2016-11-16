### MVC routes
. `imho.kg`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Главная_  
  
. `imho.kg/companies/:id`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница Комании_  
  
. `imho.kg/companies/:id/review`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница отзывов о Компании_  
  
. `imho.kg/categories/:id`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница Категории компаний (КАТАЛОГ)_  
  
. `imho.kg/users/:id`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Станица информации о Пользователе_  
  
  
#### Devise routes
. `imho.kg/sign_in`	    `          `   #device login
*imho.kg/sign_out    `          `   #device logout
*imho.kg/sign_up	    `          `   #sign_up



get imho.kg/categoty/:id   `          `   #page_number , as category_path    #Категории компаний

get imho.kg/votes/add   `          `   #добавление отзыва



### AJAX

get imho.kg/ajax_get_negative_posts   `          `   #Отрицательные отзывы {Главная страница}

get imho.kg/ajax_get_positive_posts   `          `   #Позитивные отзывы {Главная страница}

get imho.kg/ajax_get_company_existance   `          `   #На форме добавления поста

post imho.kg/ajax_post_add_rating   `          `   #Для добавления звездочек



### Partial Convention
partials/_comment_item.html.erb

partials/_company_item.html.erb

partials/_subcomment_item.html.erb