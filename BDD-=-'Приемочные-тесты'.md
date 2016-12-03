## Для того чтобы тестить свои app, нам нужно настроить свое окружение для тестов.  
   
### 1 В первую очередь надо добавить нужные нам гемы в Gemfile  


group :test do  
  gem 'rspec-rails'  
  gem 'database_cleaner'  
  gem 'cucumber-rails', :require => false  
  gem 'launchy'  
  gem 'selenium-webdriver'  
  gem 'poltergeist'  
end  
  
  
Разберем их по частям:  
* gem 'spec-rails' 
