### Изучаем ROR и JS на интересном проекте

Мы будем делать сервис по поиску единомышленников. Это сайт на котором каждый пользователь может разместить свою идею, предложение, проект, а другие пользователи сайта могут к данному проекту присоедениться.

### Проверка залогинившегося юзера

Перед выполнением любого метода в контроллерах с помощью вызова `before_action :check_login` мы вызываем метод `check_login`

```ruby
class ApplicationController < ActionController::Base
  # Prevent CSRF attacks by raising an exception.
  # For APIs, you may want to use :null_session instead.
  protect_from_forgery with: :exception
  before_action :check_login
  
  private
  
  def check_login
    @current_user ||= User.where(id: session[:user_id]).first
  end  
  
end
```
Метод `check_login` проверяет есть ли в куках запись сеcсии с номером `id` пользователя и если есть то находит этого юзера и записывает его в переменную `@current_user`. Данная переменная будет доступна в наших контроллерах и вьюхах. 

### Вывод списка идей

По умолчанию у нас стоит роут `root 'main#index'` котрый передает управление методу `index` в контроллере `main`

```ruby
class MainController < ApplicationController
  def index
    @ideas = Idea.all.order(id: :desc)
  end
end
```

Данный метод просто запрашивает все записи из модели `Idea` в переменную `@ideas`. Затем управление передается во выюху `index.html.erb`


### Вьюха index.html.erb

Первый блок вьюхи это отображение меню

```erb
<div class="menu">
    <div class="wrapper"  >
      <div class="cf">
            <div class="menu_text">Поиск единомышленников </div>
            <div class="menu_button">
                <% if @current_user%>
                <%= @current_user.name %>
                 <% else %>
                <a  class="a_button" href='/auth/vkontakte'>Войти через вк</a></div>
            <% end %>
         </div>  
    </div>
</div>   
```

Здесь мы проверяем наличие `@current_user` и если он есть то выводим его имя, а если нет, то выводим кнопку входа через вконтакте.


Затем идет блок с кнопкой добавить идею. Данна конпка отображается только если юзер залогинился.
При нажатии на эту кнопку с помоштю JQuery отображается форма идеи а сама кнопка скрывается

```erb
<div class="add_idea">
    <div class="wrapper">
        <%if @current_user%>
			<div id="add_idea_button">добавить идею</div>
		<%end %>
        <div id="add_idea_form">
            <form action="/api/new_idea" class="" id="idea-form" method="post"
            name="idea-form">
                <div class="form_wrapper">
                    <label>Заголовок</label>
                    <input class="form-control" name="header" placeholder="" type="text">
                    <label>Текст</label> 
                    <textarea class="form-control" name="body" rows="10"></textarea>
                    <input name= "authenticity_token" type="hidden" 
                    value="<%= form_authenticity_token %>">
                    <label>Видео</label> 
                    <input class="form-control" name="video" placeholder=
                    "например: https://www.youtube.com/watch?v=maX7jD6vGio" type="text">
                </div>
                <div id="add_post_button">
                    Отправить
                </div>
            </form>
        </div>
    </div>
</div>   
```

Вот код JS, ответственный за отображение формы ввода идеи при нажатии на кнопку 'добавить идею'

```javascript
 $('#add_idea_button').on('click', function(){
        $(this).hide(200);
        $('#add_idea_form').show(200);
        
});
```
Данный код отправляет форму 

```javascript
$('#add_post_button').on('click', function(){
	$("#idea-form").submit();
});
```
Обратите внимание на кнопку `#add_post_button` я не стал использовать тег кнопки `<button>`, вместо этого я стилизовал под кнопку обычный `<div>` и назначил клику на этот div событие - отправку формы. Сделал я это для того чтобы было легче прописывать стили, так как у кнопки уже есть некоторое отображение по умолчанию и его пришлось бы переопределять. 

Ну и наконец, последняя часть кода, которая выводит список идей из переменной `@ideas`

```erb
<div class="idea">
    <div class="wrapper">
        <% for idea in @ideas %>
        <div class="one_idea">
            <h2><%= idea.header%></h2>
                <%if !idea.video.to_s.empty? %>
                <div class="youtube" id="<%= idea.video.split('?v=')[1] %>">
                    <%= image_tag "yt.png", class: "yt" %>
                </div>
                <% end %>
                
            <p><%= idea.body %></p>
            
            <div class="join_status cf">
                <div class="joined">
                    <% count = FollowIdea.where(idea_id: idea).count %>
                    <% unless count == 0 %>
                        <a class="a_joined" href="">присоеденилось:
                    <%= count %></a> 
                    <% end %>
                </div>
                <div class="join">
                    <% if FollowIdea.where(user_id: @current_user, idea_id: idea).empty? %>
                        <a class="a_join" href='/auth/vkontakte'>присоедениться</a> 
                    <% else %> 
                        вы присоеденились
                    <% end %>
                </div>
            </div>
            
            <div class="sususers">
                <% idea.users.each.with_index do |user, index| %> 
                <a class="" href="https://vk.com/id<%=user.uid%>"><%= user.name%></a><span>, </span>
                <% end %>
            </div>
        </div>
        <% end %>
    </div>
</div>
```

Давайте разберем этот код по кусочкам. Вот это цикл `for in` с помощью котрого мы перебираем все идеи которые находятся в переменной `@ideas`

```erb
<div class="idea">
    <div class="wrapper">
        <% for idea in @ideas %>
        <div class="one_idea">
		
			...
		
		</div>
        <% end %>
    </div>
</div>
```
выводим заголовок идеи

```erb
<h2><%= idea.header%></h2>
```
Если к идеи было прикреплено видео, то выводим это видео

```erb
<%if !idea.video.to_s.empty? %>
     <div class="youtube" id="<%= idea.video.split('?v=')[1] %>">
         <%= image_tag "yt.png", class: "yt" %>
     </div>
<% end %>
```
эта строчка просто выводит иконку ютуб по центру видео

```erb
	<%= image_tag "yt.png", class: "yt" %>
```

А вот здесь здесь мы прописываем в id дива адрес видео с ютуба. 

```erb
<div class="youtube" id="<%= idea.video.split('?v=')[1] %>">
```

Дальнейшая обработка данного дива проходит с помошью вот такого кода JS

```javascript
var youtube = function() {

	$(".youtube").each(function() {

		// определение миниатюры
		$(this).css('background-image', 'url(http://i.ytimg.com/vi/' + this.id + '/sddefault.jpg)');

		$(document).delegate('#' + this.id, 'click', function() {
			// формируем ссылку со включенной опцией autoplay
			var iframe_url = "https://www.youtube.com/embed/" + this.id + "?autoplay=1&autohide=1&rel=0";
			
			// Формируем элемент iframe
			var iframe = $('<iframe/>', {'frameborder': '0', 'src': iframe_url});

			// Замена миниатюры плеером
			$(this).replaceWith(iframe);
		});
	});

}; 

youtube();
```
Выводим текст идеи

```erb
<p><%= idea.body %></p>
```

Выводим число присоеденившихся и кнопку "присоедениться"

```erb            
<div class="join_status cf">
	<div class="joined">
		<% count = FollowIdea.where(idea_id: idea).count %>
		<% unless count == 0 %>
			<a class="a_joined" href="">присоеденилось:
		<%= count %></a> 
		<% end %>
	</div>
	<div class="join">
		<% if FollowIdea.where(user_id: @current_user, idea_id: idea).empty? %>
			<% if  @current_user%>
				<a class="a_join" href='/susc/<%= idea.id %>'>присоедениться</a> 
			<% else %>
				<a class="a_join" href='/auth/vkontakte'>присоедениться</a>
			<% end %>
			
		<% else %> 
			вы присоеденились
		<% end %>
	</div>
</div>
```

Выводим перечень присоеденившихся

```erb 
<div class="sususers">
		<% idea.users.each.with_index do |user, index| %> 
		<a class="" href="https://vk.com/id<%=user.uid%>"><%= user.name%></a><span>, </span>
		<% end %>
</div>
```

По умолчанию перечень присоеденившисхся находися в див со свойством `display:none;` и не отображается. Показ данного дива включается при клике на ссылку с классом a_joined с помощью такого скрипта


```javascript
$('.a_joined').on('click', function(e) {
	e.preventDefault();
	$(this).parent().parent().parent().find('.sususers').show(200);

});
```
Теперь давайте разберем второй контроллер `api_controller.rb` Метод  `new_idea` записывает в базу данных новую идею. данный метод вызывается при отправке формы так как у нас в роутах прописано `post 'api/new_idea'`

```erb
def new_idea
   @idea = Idea.create(header: params[:header], body: params[:body], video: params[:video], user_id: @current_user.id)
   redirect_to root_url
end
```
Метод `susc` осуществляет подписку пользователя на идею и вызывается при клике на конппку подписаться, соответсвюущий роут - `get '/susc/:id', to: 'api#susc'`

```erb
def susc
    i = Idea.find(params[:id])
    @current_user.follow_ideas.create(idea: i)
    redirect_to root_url
  end  
```

Метод `set_session` вызывается гемом авторизации `omniauth` после того как данный гем получит отклик от вконтакте, соответсвюущий роут - `get '/auth/:provider/callback', to: 'api#set_session'`


```erb
def set_session
      
    req = request.env['omniauth.auth']
    user = User.where(provider: req.provider, uid: req.uid).first 
    
    unless user
      user =  User.create(name: req.info.name, provider: req.provider, uid: req.uid)
    end
    
    session[:user_id] = user.id
    redirect_to root_url
end 

```

```erb
def exit
 session[:user_id] = nil
 redirect_to root_url
end 
```



