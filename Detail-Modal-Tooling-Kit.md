### How the modal is called

From Sidebar controller, 

$rootScope.$broadcast("detail_doc_view:ready", {doc: doc});

This will broadcast to scope that detail doc view is ready.