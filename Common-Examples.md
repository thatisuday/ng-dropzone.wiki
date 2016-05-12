# # Simple Dropzone
**HTML**
```
<div ng-controller="drop1Controller">
    <div id="dropzone1" class="dropzone" options="dzOptions" callbacks="dzCallbacks" ng-dropzone></div>
</div>
```

**JavaScript**
```
Dropzone.autoDiscover = false;
var myNgApp = angular.module('myNgApp', ['thatisuday.dropzone']);

myNgApp.config(function(dropzoneOpsProvider){
	dropzoneOpsProvider.setOptions({
		url : '/upload_1.php',
		acceptedFiles : 'image/jpeg, images/jpg, image/png',
		addRemoveLinks : true,
		dictDefaultMessage : 'Click to add or drop photos',
		dictRemoveFile : 'Remove photo',
		dictResponseError : 'Could not upload this photo'
	});
});

myNgApp.controller('drop1Controller', function($scope, $timeout){
	$scope.dzOptions = {
		paramName : 'photo',
		maxFilesize : '10'
	};
	
	$scope.dzCallbacks = {
		'addedfile' : function(file){
			console.info('File added from dropzone 1.', file);
		}
	};
});
```