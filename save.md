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