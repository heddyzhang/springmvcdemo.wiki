package net.codejava.servlet;

import java.io.BufferedReader;
import java.io.File;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.MultipartConfig;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.Part;

@WebServlet("/UploadServlet")
@MultipartConfig(fileSizeThreshold=1024*1024*2,	// 2MB
				 maxFileSize=1024*1024*10,		// 10MB
				 maxRequestSize=1024*1024*50)	// 50MB
public class UploadServlet extends HttpServlet {

	/**
	 * Name of the directory where uploaded files will be saved, relative to
	 * the web application directory.
	 */
	private static final String SAVE_DIR = "uploadFiles";

	/**
	 * handles file upload
	 */
	protected void doPost(HttpServletRequest request,
			HttpServletResponse response) throws ServletException, IOException {
		// gets absolute path of the web application
		String appPath = request.getServletContext().getRealPath("");

		// constructs path of the directory to save uploaded file
		//String savePath = appPath + File.separator + SAVE_DIR;
		String savePath = "c:\\uploadtest";
		String fileName = "";
		long filesize = 0;
		// creates the save directory if it does not exists
		File fileSaveDir = new File(savePath);
		if (!fileSaveDir.exists()) {
			fileSaveDir.mkdir();
		}

		for (Part part : request.getParts()) {
			fileName = extractFileName(part);
			filesize = part.getSize();
			// refines the fileName in case it is an absolute path
			fileName = new File(fileName).getName();
			part.write(savePath + File.separator + fileName);
		}

        //String responseJson = "{""name"" : "" + file + "","size" : "" + size + ""}";
        String responseJson = "{\"name\":\"" + fileName + "\",\"size\":\"" + filesize + "\"}";
        response.setContentType("application/json;charset=UTF-8"); // ドメイン許可設定
        response.setHeader("Access-Control-Allow-Origin", "*");
        PrintWriter out = response.getWriter();
        out.print(responseJson);
	}

//	 @Override
//	    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException,
//	            IOException {
//
//	        for (Part part : request.getParts()) {
//	            System.out.println(part.getName());
//	            System.out.println(part.getContentType());
//	            System.out.println(part.getSubmittedFileName());
//	            System.out.println(part.getSize());
//	            if ("text/plain".equals(part.getContentType())) {
//	                try (InputStream is = part.getInputStream();
//	                        InputStreamReader r = new InputStreamReader(is);
//	                        BufferedReader br = new BufferedReader(r)) {
//	                    System.out.println(br.readLine());
//	                }
//	            }
//	        }
//
//	        //String responseJson = "{""name"" : "" + file + "","size" : "" + size + ""}";
//	        String str = "{" + "\"" + "name" + "\"" + ":" + 30.23 + "," + "\"" + "longitude"
//	                + "\"" + ":" + 114.57 + "}";
//	        String responseJson = "{\"responseMessage\" : \" + file + "\"";
//	        response.setContentType("application/json;charset=UTF-8"); // ドメイン許可設定
//	        response.setHeader("Access-Control-Allow-Origin", "*");
//	        PrintWriter out = response.getWriter();
//	        out.print(responseJson);
//	    }


	/**
	 * Extracts file name from HTTP header content-disposition
	 */
	private String extractFileName(Part part) {
		String contentDisp = part.getHeader("content-disposition");
		String[] items = contentDisp.split(";");
		for (String s : items) {
			if (s.trim().startsWith("filename")) {
				return s.substring(s.indexOf("=") + 2, s.length()-1);
			}
		}
		return "";
	}
}