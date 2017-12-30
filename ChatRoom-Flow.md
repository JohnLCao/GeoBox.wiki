### fuzzySearchResult_chatroom

### ctrl.openRoom(room)

$ctrl.openRoom = function(room){
		$rootScope.$broadcast("chatroom:ready", {room: room});
	}

## Detail Modal
object data="{{$ctrl.baseUrl}}/messages"

$ctrl.baseUrl = UserService.baseUrl;

in routes

resources :messages, module: 'chatroom'

GET /messages
		def index
			@messages = Message.all
		end

in index.html

  <%= render "chatroom/messages/chatroom" 

### in chatroom.html

   <%= show_communications(@messages).html_safe %>

What is the meaning of this?
 