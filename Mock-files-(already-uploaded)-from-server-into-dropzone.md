```html
<div ng-controller="dropController">
	<div class="dropzone" options="dzOptions" callbacks="dzCallbacks" methods="dzMethods" ng-dropzone></div>
</div>
```

```js
<script type="text/javascript">
	Dropzone.autoDiscover = false;
	var myNgApp = angular.module('myNgApp', ['thatisuday.dropzone']);

	// Global dropzone config (optional)
	myNgApp.config(function(dropzoneOpsProvider){
		dropzoneOpsProvider.setOptions({
			url : '/upload',
			acceptedFiles : 'image/jpeg, images/jpg, image/png',
			addRemoveLinks : true,
			dictDefaultMessage : 'Click to add or drop photos (10 max)',
			dictRemoveFile : 'Remove photo',
			dictResponseError : 'Could not upload this photo'
		});
	});

	// Controller
	myNgApp.controller('dropController', function($scope, $timeout){
		
		// dropzone instance options
		$scope.dzOptions = {
			paramName : 'photo',
			maxFilesize : '10',
			maxFiles : '10'
		};
		

		// files to mock
		// file name can be random string
		// set size to a number lower that maxFilesize
		// set isMock to true, as this will help us identify if any added file is mock file
		var demoThumbUrl = "http://i.imgur.com/BwTuOlQ.jpg";
		$scope.mockFiles = [
			{name:'mock_file_1', size : 5000, isMock : true, serverImgUrl : demoThumbUrl},
			{name:'mock_file_2', size : 5000, isMock : true, serverImgUrl : demoThumbUrl},
			{name:'mock_file_2', size : 5000, isMock : true, serverImgUrl : demoThumbUrl}
		];


		// setting methods transport object
		// wrap methods in $timeout to call methods after current digest cycle
		$scope.myDz = null;
		$scope.dzMethods = {};
	    $timeout(function(){
	    	
	    	// get dropzone instance to emit some events
	    	$scope.myDz = $scope.dzMethods.getDropzone();

	    	// emit `addedfile` event with mock files
	    	// emit `complete` event for mockfile as they are already uploaded
	    	// decrease `maxFiles` count by one as we keep adding mock file
	    	// push mock file dropzone
	    	$scope.mockFiles.forEach(function(mockFile){
	    		$scope.myDz.emit('addedfile', mockFile);
	    		$scope.myDz.emit('complete', mockFile);
	    		$scope.myDz.options.maxFiles = $scope.myDz.options.maxFiles - 1;
	    		$scope.myDz.files.push(mockFile);
	    	});

	    });


	    // setting callbacks
		$scope.dzCallbacks = {
			'addedfile' : function(file){
				// If added file is a mock file
				// create thumbnail from url provided by server in mock file array
				if(file.isMock){
					$scope.myDz.createThumbnailFromUrl(file, file.serverImgUrl, null, true);
				}
			}
		};
	});
</script>
```

***

### [Preview](https://rawgit.com/thatisuday/ng-dropzone/master/demo/server-mock.html)

***

### Precautions

Dropzone is made to upload files, not as previewer. Hence only populate Dropzone if total number of files to contain on a server is fixed or set `maxFiles` value to a big number like `999999999` which means there is no file upload limit (_do not use null_). Do not use manual upload, as mock file is not a Dropzone File object. Hence uploading mock file JavaScript object along with File object will cause Dropzone or internal server error.

