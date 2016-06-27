# [Simple Dropzone](https://embed.plnkr.co/KVyzdoyeO504zKmenW1z/)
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


***

# [Dropzone with methods](https://embed.plnkr.co/OBJxKAfJBGZWLtBjRt4d/)
**HTML**
```
<div ng-controller="drop2Controller">
	<div style="text-align:center;" id="startUpload" ng-show="showBtns">
		<button ng-click="dzMethods.processQueue();">Start Uploading</button>
		<button ng-click="dzMethods.removeAllFiles();">Remove All Files</button>
		<button ng-click="dzMethods.removeFile(lastFile);">Remove Last File</button>
		<button ng-click="getDropzone();">Get getDropzone instance</button>
		<button ng-click="getFiles();">Get total files</button>
	</div>
	<div id="dropzone2" class="dropzone sm" options="dzOptions" methods="dzMethods" callbacks="dzCallbacks" ng-dropzone></div>
</div>
```

**JavaScript**
```
myNgApp.controller('drop2Controller', function($scope, $timeout){
	$scope.showBtns = false;
	$scope.lastFile = null;
	$scope.getDropzone = function(){
		console.log($scope.dzMethods.getDropzone());
		alert('Check console log.');
	};
	$scope.getFiles = function(){
		console.log($scope.dzMethods.getAllFiles());
		alert('Check console log.');
	};
	
	$scope.dzOptions = {
		url : '/upload_2.php',
		dictDefaultMessage : 'Add files to show dropzone methods (few)',
		acceptedFiles : 'image/jpeg',
		parallelUploads : 5,
		autoProcessQueue : false
	};
	
	$scope.dzMethods = {};
	
	$scope.dzCallbacks = {
		'addedfile' : function(file){
			$scope.showBtns = true;
			$scope.lastFile = file;
		},
		'error' : function(file, xhr){
			console.warn('File failed to upload from dropzone 2.', file, xhr);
		}
	};
});
```

***

# [Button Dropzone](https://embed.plnkr.co/vnF11qzfEtSecE2fxg6F/)
**HTML**
```
<div ng-controller="drop3Controller" style="text-align:center;">
	<button id="buttonDropzone" style="position:relative;">
		<div id="dropzone3" class="dropzone" options="dzOptions" callbacks="dzCallbacks" ng-dropzone></div>
		Upload Profile Pic
	</button>
</div>
```

**CSS**
```
#buttonDropzone{
	position:relative;
}
#buttonDropzone .dropzone{
	opacity: 0;
	top: 0;
	right: 0;
	bottom: 0;
	left: 0;
	position: absolute;
        z-index:2;
}
```

**JavaScript**
```
myNgApp.controller('drop3Controller', function($scope, $timeout){
	$scope.dzOptions = {
		hiddenInputContainer : '#buttonDropzone'
                clickable : true,
                previewsContainer : false,
	};
	
	$scope.dzCallbacks = {
		'addedfile' : function(file){
			console.info('File added from dropzone 1.', file);
		}
	};
});
```