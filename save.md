<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
    "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>File Upload</title>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.2.4/jquery.min.js"></script>
<script src="js/vendor/jquery.ui.widget.js"></script>
<script src="js/jquery.iframe-transport.js"></script>
<script src="js/jquery.fileupload.js"></script>
<link rel="stylesheet" href="css/jquery.fileupload.css" />
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
<script type="text/javascript">
	$(function() {
		'use strict';

		var url = "/UploadServlet30/UploadServlet";
		$('#fileupload').fileupload({
			url : url,
			dataType: 'json',
			done : function(e, data) {
				$.each(data.files, function(index, file) {
					 alert("success!");

					$('<p/>').text(file.name).appendTo(document.body);
				});
			},
			fail: function (data) {
		        alert("Fail!");
		    },
		});
	});
</script>
</head>
<body>
	<div class="container">
		<div class="row">
			<div class="panel panel-primary">
				<div class="panel-heading">test</div>
				<div class="panel-body">
					<div class="row">
						<iframe width="100%" height="300" id="childUpload"
							src="/UploadServlet30/upload2inner.jsp">
							<div class="col-xs-2 col-xs-offset-5 ">
								<span class="btn btn-success fileinput-button"> <span>ファイル選択</span>
									<!-- The file input field used as target for the file upload widget -->
									<input id="fileupload" type="file" name="files[]"
									multiple="multiple">
								</span>

							</div>
						</iframe>
					</div>
					<div class="row">
						<div class="col-xs-2 col-xs-offset-5">
							<input type="button" id="btnInsert"
								class="btn btn-success btn-block" value="新規登録" />
						</div>
					</div>
				</div>
			</div>
		</div>
		<br>
</body>
</html>

<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
    "http://www.w3.org/TR/html4/loose.dtd">
<html>
<style>
.bar {
    height: 18px;
    background: green;
}
</style>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
<title>File Upload</title>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.2.4/jquery.min.js"></script>
<script src="js/vendor/jquery.ui.widget.js"></script>
<script src="js/jquery.iframe-transport.js"></script>
<script src="js/jquery.fileupload.js"></script>
<link rel="stylesheet" href="css/jquery.fileupload.css" />
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
<script type="text/javascript">
	$(function() {
		'use strict';

		var url = "/UploadServlet30/UploadServlet";
		$('#fileupload').fileupload({
			url : url,
			dataType: 'json',
			done : function(e, data) {

				$.each(data.files, function(index, file) {
					 //alert("success!");
					$('<p/>').text('[complete] File upload completed.File name: ' + file.name +'. File size: '+ file.size + 'byte.').appendTo(document.body);
				});
			},
			fail: function (data) {
		        alert("Fail!");
		    },
		});
	});
</script>
</head>
<body>
<div class="container">
<div class="row"><div class="col-xs-6 col-xs-offset-3"><h3>ここにファイルをドロップ</h3></div></div>
<div class="row"><div class="col-xs-6 col-xs-offset-3"><h3>または</h3></div></div>

	<div class="row">

		<div class="col-xs-2 col-xs-offset-5 ">

			<span class="btn btn-success fileinput-button">ファイル選択
				<!-- The file input field used as target for the file upload widget -->
				<input id="fileupload" type="file" name="files[]"
				multiple="multiple">
			</span>

		</div>

	</div>

</div>
	<br>
	<br>

</body>

</html>