### How the modal is called

From Sidebar controller, 

$rootScope.$broadcast("detail_doc_view:ready", {doc: doc});

This will broadcast to scope that detail doc view is ready.

### In modal controller

    $scope.$on('detail_doc_view:ready', function(event, data){
        showDoc(data.doc);
    });

handles how the modal is shown.

### In func showDoc

    $("#docModal").modal("show");

### In modal html

id == 'docModal' 

modal body : object data="{{$ctrl.detailDoc.download_url}}" width="100%" height="100%" 

### handle detail modal in book

in modal.html

   a ng-repeat="doc in $ctrl.fuzzySearchResult" ng-click="$ctrl.openDoc(doc)"

openDoc(doc) will do same as before