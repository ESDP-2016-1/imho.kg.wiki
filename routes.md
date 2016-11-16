### MVC routes
. `imho.kg`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Главная_  
  
. `imho.kg/companies/:id`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница Комании_  
  
. `imho.kg/companies/:id/review`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница отзывов о Компании_  
  
. `imho.kg/categories/:id`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница Категории компаний (КАТАЛОГ)_  
  
. `imho.kg/users/:id`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Станица информации о Пользователе_  
  
  
#### Devise routes
. `imho.kg/sign_in`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница входа_  
  
. `imho.kg/sign_out`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница выхода Пользователя_  
  
. `imho.kg/sign_up`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница регистрации Пользователя_  
  
. `imho.kg/recovery`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница восстановления пароля Пользователя_  
  
. `imho.kg/myaccount`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница профиля Пользователя прошедшего авторизацию_  
  
. `imho.kg/myaccount/:id/edit`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  _Страница редактирования профиля Пользователя_  
  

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