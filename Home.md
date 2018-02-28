//配列に分割
var arr = targetList.split(/&#13;&#10;/);

for (var i = 0; i < arr.length; i++){
    console.log(arr[i]);
}

		function func_toAddTarget(tarSeq){
			var f = document.getElementById("activity");
			var targetList = f.targetList.value;
			f.action = "<%=request.getContextPath()%>" + "/addTargetList/index?tarSeq=" + tarSeq;
			f.submit();
		}

<%-- 2017/10/30 リンク追加 Add Start --%>
		function func_targetList(){
			var f = document.getElementById("activity");
			var targetList = f.targetList.value;
			var tarSeq = "301";
			var tarName = "TESTた";
			var link = "<a href='javascript:func_toAddTarget(" + tarSeq + ")'>" + tarName + "</a><br>"
			link = link + "<a href='javascript:func_toAddTarget(" + tarSeq + ")'>" + tarName + "</a><br>"
			$("#test").html(link);

		}
<%-- 2017/10/30 リンク追加 Add End --%>
http://www.nailedtothex.org/roller/kyle/entry/articles-web-jqueryfileul
http://www.codejava.net/java-ee/servlet/java-file-upload-example-with-servlet-30-api
package jp.co.toshiba.cs;

import java.io.BufferedInputStream;
import java.io.BufferedOutputStream;
import java.io.BufferedReader;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.util.zip.ZipEntry;
import java.util.zip.ZipOutputStream;

import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.annotation.MultipartConfig;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.Part;

@WebServlet("/upload")
@MultipartConfig(location = "C:/workspase/ecrmFile/CS/temp/", fileSizeThreshold = 1024 * 1024, maxFileSize = 1024 * 1024 * 1000, maxRequestSize = 1024 * 1024 * 1000 * 5)
public class UploadReceiveServlet extends HttpServlet {
	private static final long serialVersionUID = 1L;

	@Override
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		String file = "";
		long size = 0;

		ServletContext con = getServletContext();
		String tempPath = con.getInitParameter("tempPath");
		String commondPath = con.getInitParameter("commondPath");

		for (Part part : request.getParts()) {
			file = getFilename(part);
			if(file == null) {
				continue;
			}
			size = part.getSize();
			part.write(file);
			request.setAttribute("fileName", file);
			createZip(file, request.getParameter("CountFileSeq"), tempPath);

//			String commandS = commondPath + "eCRM_CREATE_NETWORK_DRIVE.bat"
//					+ " \"0003\""
//					+ " \"1\"";

			String command = commondPath + "eCRM_FILE_UPLOAD.bat"
					+ " \"" + request.getParameter("Seq") + "\""
					+ " \"" + request.getParameter("BuildingId") + "\""
					+ " \"" + request.getParameter("CountFileSeq") + ".zip" + "\""
					+ " \"" + tempPath + "\""
					+ " 90";

//			String commandE = commondPath + "eCRM_DELETE_NETWORK_DRIVE.bat"
//					+ " 90";
			/*
			try {

				Process process = new ProcessBuilder(commandS).start();
				int i = process.waitFor();
				InputStream in = process.getInputStream();
				printInputStream(in);
				//Runtime.getRuntime().exec(commandS);
				//Runtime.getRuntime().exec(command);
				//Runtime.getRuntime().exec(commandE);
				// int r;
				// try {
				// r = p.waitFor();
				// } catch (InterruptedException e) {
				// // TODO 自動生成された catch ブロック
				// e.printStackTrace();
				// }

			} catch (IOException e) {
				System.out.println(e);

			} catch (InterruptedException e) {
				// TODO 自動生成された catch ブロック
				e.printStackTrace();

			}
			*/
			try {

        		Runtime r = Runtime.getRuntime();

//				Process process = new ProcessBuilder(commandS).start();
//				process = r.exec(commandS);
//				printInputStream(process.getInputStream());
//				process.waitFor();

				Process process2 = new ProcessBuilder(command).start();
				process2 = r.exec(command);
				printInputStream(process2.getInputStream());
				process2.waitFor();

//				r.exec(commandE);
			} catch (Exception e) {
				// TODO 自動生成された catch ブロック
				e.printStackTrace();
			}
		}
		String responseJson = "{\"name\" : \"" + file + "\",\"size\" : \"" + size + "\"}";
		response.setContentType("application/json;charset=UTF-8");
		// ドメイン許可設定
		response.setHeader("Access-Control-Allow-Origin", "*");
		PrintWriter out = response.getWriter();
		out.print(responseJson);
	}

	@Override
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		doPost(request, response);
		// response.setHeader("Access-Control-Allow-Origin", "*");
	}

	private String getFilename(Part part) {
		for (String cd : part.getHeader("Content-Disposition").split(";")) {
			if (cd.trim().startsWith("filename")) {
				return cd.substring(cd.indexOf('=') + 1).trim().replace("\"", "");
			}
		}
		return null;
	}

	private void createZip(String filename, String fileSeq, String path) {

		File file = new File(path + filename);
		ZipOutputStream zos = null;
		try {
			zos = new ZipOutputStream(new BufferedOutputStream(
					new FileOutputStream(new File(path + fileSeq + ".zip"))));
			createZip(zos, file);
			file.delete();
		} catch (IOException e) {
			e.printStackTrace();
		} finally {
			// IOUtils.closeQuietly(zos);
			try {
				zos.close();
			} catch (IOException e) {
			}
		}
	}

	private void createZip(ZipOutputStream zos, File file) throws IOException {
		byte[] buf = new byte[1024];
		InputStream is = null;
		try {
			ZipEntry entry = new ZipEntry(file.getName());
			zos.putNextEntry(entry);
			is = new BufferedInputStream(new FileInputStream(file));
			int len = 0;
			while ((len = is.read(buf)) != -1) {
				zos.write(buf, 0, len);
			}
		} finally {
			// IOUtils.closeQuietly(is);
			is.close();
		}
	}
	public static void printInputStream(InputStream is) throws IOException {
		BufferedReader br = new BufferedReader(new InputStreamReader(is));
		try {
			for (;;) {
				String line = br.readLine();
				if (line == null) break;
				System.out.println(line);
			}
		} finally {
			br.close();
		}
	}
}



upload.html
<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="utf-8">
		<meta http-equiv="X-UA-Compatible" content="IE=edge">
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<meta name="description" content="">
		<meta name="author" content="">
		<style>
			#btn btn-success fileinput-button pre {
		    	padding: 10px 0;
		    	border-bottom: 1px solid #ccc;
		    	text-align: left;
		    	font-size: 12px;
		    	text-align: center;
				color: #000000;
				border-radius: 4px;
				overflow: hidden;
				-webkit-transition: .3s ease;
				-moz-transition: .3s ease;
				-o-transition: .3s ease;
				transition: .3s ease;
				font-size: 10pt;
			}

			* {
				text-align: center;
				color: #000000;
				border-radius: 4px;
				overflow: hidden;
				-webkit-transition: .3s ease;
				-moz-transition: .3s ease;
				-o-transition: .3s ease;
				transition: .3s ease;
				font-size: 10pt;
			}

			.File {
				left: 50%;
				line-height: 1em;
				text-align: center;
				color: #000000;
				border-radius: 4px;
				overflow: hidden;
				-webkit-transition: .3s ease;
				-moz-transition: .3s ease;
				-o-transition: .3s ease;
				transition: .3s ease;
				font-size: 10pt;
			}

			.drag-drop-buttons {
				position: absolute;
				text-align: center;
				color: #000000;
				border-radius: 4px;
				overflow: hidden;
				-webkit-transition: .3s ease;
				-moz-transition: .3s ease;
				-o-transition: .3s ease;
				transition: .3s ease;
				font-size: 10pt;
			}
/*
			.uploadButton {
				border-style: dashed;
				border-width: thin;
				line-height: 1em;
				text-align: center;
				color: #000000;
				border-radius: 4px;
				overflow: hidden;
				-webkit-transition: .3s ease;
				-moz-transition: .3s ease;
				-o-transition: .3s ease;
				transition: .3s ease;
				font-size: 10pt;
				background-color:white;
			}
*/
			.cancel {
				left: 50%;
				line-height: 1em;
				text-align: center;
				color: #000000;
				border-radius: 4px;
				overflow: hidden;
				-webkit-transition: .3s ease;
				-moz-transition: .3s ease;
				-o-transition: .3s ease;
				transition: .3s ease;
				font-size: 10pt;
			}

			.base {
				z-index: -999;
			    min-height: 100%;
			    min-width: 700px;
			    width: 100%;
			    height: auto;
			    position: fixed;
			    top: 0;
			    left: 0;
				/*background-color: red;*/
			}

		</style>
		<meta charset="utf-8">
		<meta http-equiv="X-UA-Compatible" content="IE=edge">
		<title>eCRM</title>
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<link rel="stylesheet" href="css/bootstrap.min.css">
		<link rel="stylesheet" href="css/style.css">
		<link rel="stylesheet" href="css/jquery.fileupload.css">
		<!--  <meta http-equiv="X-UA-Compatible" content="IE=edge">

		<meta name="description" content="">
		<meta name="author" content=""> -->
	</head>

	<body>
	<form  action="/targetBuildingFile/" class="base">
	<div id="my-container">
			<h3>ここにファイルをドロップ</h3>
			<h3>または</h3>
			<p>
				<input id="dummy" value="ファイルを選択" type="button" class="File" onClick="Dummy(event)">
				<input id="fileInput" type="file" name="image" multiple="multiple" class="drag-drop-buttons" style="visibility:hidden">
			</p>
			<a href="#" id="Cancel" onclick="location.reload();return false;" class="cancel">Cancel</a>
			<div id="files" class="files"></div>
			<input type="hidden" name="Seq" value="0" />
			<input type="hidden" name="BuildingId" value="0" />
			<input type="hidden" name="CountFileSeq" value="0" />
			<input type="hidden" name="jsessionid" value="0" />
	</div>
	</form>
	<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.2.4/jquery.min.js"></script>
	<script src="https://blueimp.github.io/JavaScript-Load-Image/js/load-image.all.min.js"></script>
	<script src="https://blueimp.github.io/JavaScript-Canvas-to-Blob/js/canvas-to-blob.min.js"></script>
	<script src="js/bootstrap.min.js"></script>
	<script src="js/jQuery-File-Upload/vendor/jquery.ui.widget.js"></script>
	<script src="js/jQuery-File-Upload/jquery.iframe-transport.js"></script>
	<script src="js/jQuery-File-Upload/jquery.fileupload.js"></script>
	<script src="js/jQuery-File-Upload/jquery.fileupload-process.js"></script>
	<script src="js/jQuery-File-Upload/jquery.fileupload-image.js"></script>
	<script src="js/jQuery-File-Upload/jquery.fileupload-video.js"></script>
	<script src="js/jQuery-File-Upload/jquery.fileupload-validate.js"></script>
	<script type="text/javascript">
			$(document).ready(function() {
					$('#Cancel').hide();
					'use strict';
					var url = '/ecrmFileManage/upload';
					window.parent.transData();
					$('#fileInput').fileupload({
						url: url,
						dataType: 'json'
					})
					.on('fileuploadstart', function (e){
						$('#dummy').hide();
						$('#Cancel').show();
					})
					.on('fileuploaddone', function (e, data){
						var file = data.result;
						$('#dummy').hide();
						$('#Cancel').text('Start Over');
						//e.stopPropagation();
						$('<p/>').text('[complete] File upload completed. File name: ' + file.name + '. File size: ' + file.size + ' byte.').appendTo('#files');
						//window.parent.document.forms[0].fileName.value = file.name;
						window.parent.fname = file.name;
						//window.parent.document.forms[0].fileSize.value = file.size;
						window.parent.fsize = file.size;
						window.parent.funcInsert();
					})
					.on('fileuploadchunksend', function (e, data){})
					.on('fileuploadchunkdone', function (e, data){})
					.on('fileuploadchunkalways', function (e, data){});

			});


/*
			var fileArea = document.getElementById('drag-drop-area');
			var fileInput = document.getElementById('fileInput');

			function doDrop(event){
				event.preventDefault();
		    	var files = event.dataTransfer.files;
				fileArea.classList.remove('dragenter');
				fileInput.files = files;
				return false;
				event.stopPropagation();
			};

			function DragOver(event){
				event.preventDefault();
			};

			function unDroppable(event){
				event.preventDefault();
				event.stopPropagation();
			};
*/
			function errorHandler(args) {
				var error;
				if (args[2]) {
					try {
						error = $.parseJSON(args[0].responseText).error.toString();
					} catch (event) {
						error = 'parsererror(' + args[2] + '): ' + args[0].responseText;
					}
				} else {
					error = args[1] + '(HTTP request failed)';
				}
				return error;
			};

			function Dummy(){
				$('#fileInput').click();
			};
			function getData(seq, buildingId, countFileSeq){
				document.forms[0].Seq.value = seq;
				document.forms[0].BuildingId.value = buildingId;
				document.forms[0].CountFileSeq.value = countFileSeq;
				document.forms[0].jsessionid.value = "72F4215A7C651F3EB3D616FEC3C755C1";
			};
		</script>
	</body>
</html>