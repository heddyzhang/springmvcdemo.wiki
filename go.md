<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="utf-8">
		<meta http-equiv="X-UA-Compatible" content="IE=edge">
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<meta name="description" content="">
		<meta name="author" content="">
		<title>eCRM</title>

		<link rel="icon" href="../img/favicon_ecrm.ico" type="image/vnd.microsoft.icon" />
		<link href="../css/jquery.dataTables.min.css" rel="stylesheet" type="text/css">
		<link href="../css/select-multiple.css" media="screen" rel="stylesheet" type="text/css">
		<link href="../css/import.css" rel="stylesheet">

		<!-- MAP関連 -->
		<script type="text/javascript" src="http://maps.google.com/maps/api/js?key=AIzaSyB9fVwsQXTQ-0ynLcFEkxK8zUVy8eLifng&language=ja"></script>
		<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>

		<script src="../js/import.js"></script>
		<script src="../js/jquery.select-multiple.js" type="text/javascript"></script>
		<script src="../js/jquery.blockUI.js"></script>

		<!-- HTML5 Shim and Respond.js IE8 support of HTML5 elements and media queries -->
		<!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
		<!--[if lt IE 9]>
			<script src="https://oss.maxcdn.com/libs/html5shiv/3.7.0/html5shiv.js"></script>
			<script src="https://oss.maxcdn.com/libs/respond.js/1.4.2/respond.min.js"></script>
		<![endif]-->

		<!-- AngularJSとWijmoのAngularディレクティブ -->
		<script type="text/javascript">
			//----------------------------------------------------
			// 初期表示
			//----------------------------------------------------
			jQuery.support.cors = true;
			// カレンダー設定
			var datepicker_option = {
				format: 'yyyy/mm/dd',
				language: 'ja',
				autoclose: true,
				clearBtn: true,
			};

			$(function() {

				// 画面の高さから背景色の幅と高さを計算する。
				var f = document.getElementById("newBuildingMapForm");
				// TODO

				//2018/03/19 add↓↓↓
				// 検索ボタン
				$("#search").click(function(){
					var f = document.getElementById("newBuildingMapForm");
//					var datefromYear = f.compDateFromYear.value;
//					var datefromMonth = f.compDateFromMonth.value;
//					var datetoYear = f.compDateToYear.value;
//					var datetoMonth = f.compDateToMonth.value;
/*
					// 指定住所
					var point = $("input[name='point']").val().trim();
					// 距離
					var range = $("input[name='range']").val().trim();

					// 指定住所が入力かつ距離が空白の場合
					if (point.length != 0 && range.length == 0) {
						ErrorDialog.show("指定住所からの距離を入力してください。");
						$("input[name='range']").focus();
						return;
					}

					// 完成時期FROMチェック
					if( ( datefromYear != "" && datefromMonth == "" ) || ( datefromYear == "" && datefromMonth != "" ) ){
						ErrorDialog.show("完成時期FROMの年月は、両方入力および選択してください。");
						f.compDateFromYear.focus();
						return;
					}

					// 完成時期TOチェック
					if( ( datetoYear != "" && datetoMonth == "" ) || ( datetoYear == "" && datetoMonth != "" ) ){
						ErrorDialog.show("完成時期TOの年月は、両方入力および選択してください。");
						f.compDateFromYear.focus();
						return;
					}

					// 完成時期範囲チェック
					if( datefromYear + datefromMonth != "" && datetoYear + datetoMonth != "" ){
						if ( parseInt(datefromYear + datefromMonth) > parseInt(datetoYear + datetoMonth)) {
							ErrorDialog.show("完成時期の範囲を正しく入力してください。");
							f.compDateFromYear.focus();
							return;
						}
					}
*/
					// コマンド設定
					$("input[name='command']").val("search");

//					f.select.value = 1;
//					f.buildingId.value = "";
//					f.resetFlg.value = 0;
					f.action = "${f:url('/newBuildingMap/search')}";
					f.submit();
					$.blockUI({message:'しばらくお待ちください'});
				});
				//2018/03/19 add↑↑↑
				//2018/03/19 add↓↓↓
				// リセットボタン
				$("#reset").click(function(){
					$("input[name='command']").val("search");
					var f = document.getElementById("newBuildingMapForm");
					f.preScreen.value = "";
					confirmDialogShow();
				});
				//2018/03/19 add↑↑↑

				// 新規登録ボタン
				$("#btnInsert").click(function(){
					// 入力チェック
					if (!buildingInputCheck()) return;
					var f = document.getElementById("newBuildingMapForm");
					f.command.value = "Insert";
					ConfirmDialog.show('登録を行います。', f,"${f:url('/newBuildingMap/insert')}");
				});

	             // 各社建物用途リスト取得 2016/07/05 Add
                $("#buildUse").change(function(){
                    $.ajax({
                        type: 'post',
                        dataType: 'json',
                        url: "${f:url('/newBuildingMap/toGetCompFromBuildUse')}",
                        cache: false,
                        data: $('#newBuildingMapForm').serializeArray(),
                        success: function (json) {
                            $("#buildUseComp").children().remove();
                            for (var i = 0; i < json.length; i++) {
                                $("#buildUseComp").append("<option value=" + json[i].itemValue + ">" + json[i].itemLabel + "</option>");
                            }
                        },
                        error: function (XMLHttpRequest, textStatus, errorThrown) {
                            <%-- プルダウンの要素取得程度の処理なのでエラー処理はさせない想定 --%>
                        }
                    });
                });
			});

			//2018/03/19 add↓↓↓
			// リセットボタン押下時
			function funcConditionReset(){
				var f = document.getElementById("newBuildingMapForm");

				f.buildingSearchName.value = "";
				f.address.value = "";
				f.ido.value = "0.0";
				f.keido.value = "0.0";

				/*		f.action = "${f:url('/newBuildingMap2/reset')}";
				f.submit();				*/
			}
			//2018/03/19 add↑↑↑
			//2018/03/19 add↓↓↓
			// 検索条件退避
			function copyValue(){
				var f = document.getElementById("newBuildingMapForm");
				f.preIdo.value = f.ido.value;
				f.preKeido.value = f.keido.value;
			}
			//2018/03/19 add↑↑↑

			// 建物登録時の入力チェック
			function buildingInputCheck(){
				// ビル名
                var bdgBuildingName = $("input[name='bdgBuildingName']").val().trim();
				if(bdgBuildingName == ""){
					ErrorDialog.show("ビル名は必須入力です");
					$("input[name='bdgBuildingName']").focus();
					return false;
				}
				//（TELC）管理番号
				var bdgManagementNo = $("input[name='bdgManagementNo']").val().trim();
                if(bdgManagementNo == ""){
                    ErrorDialog.show("（TELC）管理番号は必須入力です");
                    $("input[name='bdgManagementNo']").focus();
                    return false;
                }
                // 建物用途
                var buildUse = $("select[name='buildUse']").val().trim();
                if(buildUse == ""){
                    ErrorDialog.show("建物用途は必須入力です");
                    $("select[name='buildUse']").focus();
                    return false;
                }
                // 各社建物用途
                var buildUseComp = $("select[name='buildUseComp']").val().trim();
                if(buildUseComp == ""){
                    ErrorDialog.show("各社建物用途は必須入力です");
                    $("select[name='buildUseComp']").focus();
                    return false;
                }
				return true;
			}

			// オンロード処理
			function funcOnload(){

				var selSeq = "";
				// カレンダー
				$('.datepicker').datepicker(datepicker_option);

			    //cuntomer有無
				setformByCust();
				// 商材納入有無と保守管理有無の表示
				setformByShosai();

                var buildUse = $("select[name='buildUse']").val().trim();
                if(buildUse!=""){
                    $("#buildUse").trigger("change");
                }

				// エラーメッセージ表示
				if($(':hidden[name="errorMessage"]').val() != null){
					if($(':hidden[name="errorMessage"]').val() != ""){
						$("input[name='command']").val("");
						ErrorDialog.show($(':hidden[name="errorMessage"]').val());
						return;
					}
				}
				//2018/03/19 add↓↓↓
				if($(':hidden[name="command"]').val() != null){
					if($(':hidden[name="command"]').val() == "search" || $(':hidden[name="command"]').val() == "history"){
						if($(':hidden[name="mapFlg"]').val() == '1'){
							initializeMap();
							putCircle();
						} else {
							// 初期表示判断
							if(selSeq == "") {
								selSeq = 1;
							}
							// 建物詳細変更
//							funcBuildingName(selSeq - 1);
						}
//						activityHistory();
//						var $content = $('#data_table_history tbody');
						var wk_val = "";
						var count = 0;
					}
				}
				//2018/03/19 add↑↑↑
                // Information
                if($(':hidden[name="InfoMessage"]').val() != null){
                    if($(':hidden[name="InfoMessage"]').val() != ""){
                        alert($(':hidden[name="InfoMessage"]').val());
                        $(':hidden[name="InfoMessage"]').val("");
                        return;
                    }
                }
			}

			// 確認ダイアログ表示
			function confirmDialogShow(){
				var f = document.getElementById("buildingMapForm");
				BootstrapDialog.show({
					size: BootstrapDialog.SIZE_SMALL,
					closable: false,
					title: '確認',
					message:'検索条件をリセットします。<br>よろしいですか？',
					buttons: [{
						label: 'OK',
						id: 'okButton',
						action: function (dialog) {
						dialog.close();
						funcConditionReset();
						}
					}, {
						label: 'キャンセル',
						action: function (dialog) {
						dialog.close();
						}
					}]
				});
		}

		    //モーダル解除
		    function funcUnblockNotSearch(){
		    	createWin = null;
		    	$.unblockUI();
		    }

            // 顧客登録画面遷移
            function funcToCustomer(){
                var url = "";
                url = "/ecrm/newBuildingMap/customerSub";
                createWin = window.open(url,"customerSub","width=1000px,height=600px,menubar=no,toolbar=no,resizable=yes");
                $.blockUI({
                    message: null,
                    baseZ: 9000
                });
            }

            // 商材登録画面遷移
			function funcToCommodity(comCode){
				var url = "";
				url = "/ecrm/shosaiToroku/index?comCode=" + comCode;
				createWin = window.open(url,"shosaiToroku","width=1000px,height=600px,menubar=no,toolbar=no,resizable=yes");
				$.blockUI({
					message: null,
					baseZ: 9000
				});
			}
            // 顧客情報の有無更新
            function setformByCust(){
            	$('#custUmu').text("―");
                if ($(':hidden[name="cmdOwner"]').val() != '') {$('#custUmu').text("○");}
                if ($(':hidden[name="cmdAO"]').val()    != '') {$('#custUmu').text("○");}
                if ($(':hidden[name="cmdGC"]').val()    != '') {$('#custUmu').text("○");}
                if ($(':hidden[name="cmdSC"]').val()    != '') {$('#custUmu').text("○");}
            }

			// 商材納入有無と保守管理有無の更新
			function setformByShosai(){

				// 昇降機保守有無
				if ($(':hidden[name="eleAgrDateTo"]').val() != '') {
					$('#eleHosyu').val("○");
				} else {
					$('#eleHosyu').val("ー");
				}
				// 昇降機納入有無
				if ($(':hidden[name="eleMakerCode"]').val() != '' || $(':hidden[name="eleSpecifications"]').val() != ''
						|| $(':hidden[name="eleAgrDateTo"]').val() != ''  || $('input[name="cmdElevatorMainte"]').val() != '' ) {

					$('#eleNonyu').val("○");
				} else {
					$('#eleNonyu').val("ー");
				}

				// 空調保守有無
				if ($(':hidden[name="airAgrDateTo"]').val() != '') {
					$('#airHosyu').val("○");
				} else {
					$('#airHosyu').val("ー");
				}
				// 空調納入有無
				if ($(':hidden[name="airMakerCode"]').val() != '' || $(':hidden[name="airSpecifications"]').val() != ''
					|| $(':hidden[name="airAgrDateTo"]').val() != ''  || $('input[name="cmdAirConditionMainte"]').val() != '' ) {

					$('#airNonyu').val("○");
				} else {
					$('#airNonyu').val("ー");
				}

				// 電気設備保守有無
				if ($(':hidden[name="powerAgrDateTo"]').val() != '') {
					$('#powerHosyu').val("○");
				} else {
					$('#powerHosyu').val("ー");
				}
				// 電気設備納入有無
				if ($(':hidden[name="powerMakerCode"]').val() != '' || $(':hidden[name="powerSpecifications"]').val() != ''
					|| $(':hidden[name="powerAgrDateTo"]').val() != ''  || $('input[name="cmdPowerSupplyMainte"]').val() != '' ) {

					$('#powerNonyu').val("○");
				} else {
					$('#powerNonyu').val("ー");
				}
				// 照明保守有無
				if ($(':hidden[name="illuAgrDateTo"]').val() != '') {
					$('#illuHosyu').val("○");
				} else {
					$('#illuHosyu').val("ー");
				}
				// 照明納入有無
				if ($(':hidden[name="illuMakerCode"]').val() != '' || $(':hidden[name="illuSpecifications"]').val() != ''
					|| $(':hidden[name="illuAgrDateTo"]').val() != ''  || $('input[name="cmdIlluminationMainte"]').val() != '' ) {

					$('#illuNonyu').val("○");
				} else {
					$('#illuNonyu').val("ー");
				}
				// EMS保守有無
				if ($(':hidden[name="emsAgrDateTo"]').val() != '') {
					$('#emsHosyu').val("○");
				} else {
					$('#emsHosyu').val("ー");
				}
				// EMS納入有無
				if ($(':hidden[name="emsMakerCode"]').val() != '' || $(':hidden[name="emsSpecifications"]').val() != ''
					|| $(':hidden[name="emsAgrDateTo"]').val() != ''  || $('input[name="cmdEmsMainte"]').val() != '' ) {

					$('#emsNonyu').val("○");
				} else {
					$('#emsNonyu').val("ー");
				}
				// その他保守有無
				if ($(':hidden[name="otherAgrDateTo"]').val() != '') {
					$('#otherHosyu').val("○");
				} else {
					$('#otherHosyu').val("ー");
				}
				// その他納入有無
				if ($(':hidden[name="otherMakerCode"]').val() != '' || $(':hidden[name="otherSpecifications"]').val() != ''
					|| $(':hidden[name="otherAgrDateTo"]').val() != ''  || $('input[name="cmdOtherMainte"]').val() != '' ) {

					$('#otherNonyu').val("○");
				} else {
					$('#otherNonyu').val("ー");
				}

				// （TDS）商材詳細
				if ($(':hidden[name="detailList"]').val() == '') {
					$('#comDetail').text('詳細無');
				} else {
					$('#comDetail').text('詳細有');
				}

			}

			//2018/03/19 add↓↓↓
			//----------------------------------------------------
			// グーグルマップ関係
			//----------------------------------------------------
			var sel_ido="";
			var sel_keido="";
			var sel_level="";
			var sel_addr="";
			var sel_build="";

			var csel_ido="";
			var csel_keido="";
			var csel_level="";
			var csel_addr="";
			var csel_build="";

			// 地図を表示
			function initializeMap() {
				var Marker;
				var opts = {
					zoom: 15,
					mapTypeId: google.maps.MapTypeId.ROADMAP
				}
				//id属性に"map_canvas"を指定しdiv要素を対象とするMapsクラスのオブジェクトを作成
				map = new google.maps.Map(document.getElementById("map_canvas"),opts);

				//地図上でクリックするとマーカーを表示させ、マーカーは移動可能とするイベント登録
				google.maps.event.addListener(map, 'click',
				function(event){
					if (Marker){
						Marker.setMap(null);
					};
					try{
						InfoWindow.close();
					}catch(Exception){
					}
					var info="";
					Marker = new google.maps.Marker({
						position: event.latLng,
						draggable: true,
						map: map,
						content: info
					});
					infotable(Marker.getPosition().lat(), Marker.getPosition().lng(),map.getZoom());
					geocode();
					//マーカー移動後に座標を取得するイベントの登録
					google.maps.event.addListener(Marker,'dragend',
						function(event) {
							infotable(Marker.getPosition().lat(), Marker.getPosition().lng(),map.getZoom());
							geocode();
					});
					//ズーム変更後に倍率を取得するイベントの登録
					google.maps.event.addListener(map, 'zoom_changed',
						function(event) {
							infotable(Marker.getPosition().lat(), Marker.getPosition().lng(),map.getZoom());
					});
					// マーカークリック
					google.maps.event.addListener(Marker, 'click',
						function(event){
							markerBuilding(event);
					});
				});
				//マーカーの位置を地図座標に変換するジオコーディングの設定
				function geocode(){
					var geocoder = new google.maps.Geocoder();
					geocoder.geocode({ 'location': Marker.getPosition()},
						function(results, status) {
							if (status == google.maps.GeocoderStatus.OK && results[0]){
								var resArray = results[0].formatted_address.split(" ");
								sel_addr="";
								sel_build="";
								if(resArray.length==3){
									sel_addr=resArray[1];//alert(results[0].formatted_address.replace(/^日本, /, ''));
									sel_build=resArray[2];
								}
								if(resArray.length==2){
									sel_addr=resArray[1];//alert(results[0].formatted_address.replace(/^日本, /, ''));
								}
							}else{
								alert("Geocode 取得に失敗しました reason: "+ status);
							}
					});
				}

				//HTMLtagを更新
				 function infotable(ido,keido,level){
					 sel_ido=ido;//alert(ido);
					 sel_keido=keido;//alert(keido);
					 sel_level=level;//alert(level);
				 }
			}

/*
			// マーカーの吹き出し制御
			function map_initClick(mapSeq) {
			}
			// 吹き出し表示
			function defInfoWindows(_marker, _infoWindows, selId, buildingId) {
			}
*/
			var InfoWindow
			function markerBuilding(event){
				var info = "<table border='0' style='border-collapse: collapse;'>"
						+ "<tr><th>建物名:</th><td>" + sel_build + "</td></tr>"
						+ "<tr><th>住所:</th><td>" + sel_addr+ "</td></tr>"
						+ "<tr><th>緯度:</th><td>" + sel_ido+ "</td></tr>"
						+ "<tr><th>経度:</th><td>" + sel_keido+ "</td></tr>"
						+ "</table>"
						+"<br><div style='width:100%;text-align:center;'><input type='button' value='転記' onclick='javascript:mapMarkClickCopy(\""+sel_build+"\",\""+sel_addr+"\",\""+sel_ido+"\",\""+sel_keido+"\");'></div>";
				InfoWindow = new google.maps.InfoWindow({
						position: new google.maps.LatLng(event.latLng.lat(), event.latLng.lng()),
						content: info,
						pixelOffset: new google.maps.Size(0, -25)
					});
				InfoWindow.open(map);
			}

			function markerBuildingConst(event){
				var info = "<table border='0' style='border-collapse: collapse;'>"
						+ "<tr><th>建物名:</th><td>" + csel_build + "</td></tr>"
						+ "<tr><th>住所:</th><td>" + csel_addr+ "</td></tr>"
						+ "<tr><th>緯度:</th><td>" + csel_ido+ "</td></tr>"
						+ "<tr><th>経度:</th><td>" + csel_keido+ "</td></tr>"
						+ "</table>"
						+"<br><div style='width:100%;text-align:center;'><input type='button' value='転記' onclick='javascript:mapMarkClickCopy(\""+csel_build+"\",\""+csel_addr+"\",\""+csel_ido+"\",\""+csel_keido+"\");'></div>";
				InfoWindow = new google.maps.InfoWindow({
						position: new google.maps.LatLng(event.latLng.lat(), event.latLng.lng()),
						content: info,
						pixelOffset: new google.maps.Size(0, -25)
					});
				InfoWindow.open(map);
			}
			function mapMarkClickCopy(build,addr,ido,keido){
				var f = document.getElementById("newBuildingMapForm");
				f.bdgBuildingName.value = build;
				f.bdgAdress.value = addr;
				f.bdgLatitude.value = ido;
				f.bdgLongitude.value = keido;
			}


			// マーカーを削除
			function removerMakers() {
				for (var i=0; i<marker.length; i++) {
					marker[i].setMap(null);
				}
				marker = new Array();
			}

			// GoogleMap表示領域変更
			// 大きく
			function funcMapUp(){
				$("#map-up-div").hide();
				$("#map-down-div").show();
				$("#buildingData").hide();
				$("#mapArea").removeClass("col-xs-7");
				$("#mapArea").addClass("col-xs-12");
				google.maps.event.trigger(map,'resize');
			}
			// 小さく
			function funcMapDown(){
				$("#map-up-div").show();
				$("#map-down-div").hide();
				$("#buildingData").show();
				$("#mapArea").removeClass("col-xs-12");
				$("#mapArea").addClass("col-xs-7");
				google.maps.event.trigger(map,'resize');
			};

			// 拠点からの距離(円)
			function putCircle(){
				var ido = parseFloat($(':hidden[name="ido"]').val());
				var keido = parseFloat($(':hidden[name="keido"]').val());
				if((ido == 0) && (keido == 0)) {
					return;
				}
				var makerFlg = false;
				var obj = {
					position: new google.maps.LatLng(ido, keido), //マーカーを表示させる座標
					map: map, //マーカーを表示させる地図
					icon: "../img/yellow-dot.png" // 2017/09/27 17A_No42 Chg icon: "../img/red-dot.png"
				};
				// マーカー設定
				var thisMaker = new google.maps.Marker(obj);
				google.maps.event.addListener(thisMaker, 'click',
						function(event){
						markerBuildingConst(event);
				});

				// 地図の縮尺を変更
				if ($("#range").val() === "5"){
					map.setZoom(13);
				}
				if ($("#range").val() === "10"){
					map.setZoom(12);
				}
				if ($("#range").val() === "50"){
					map.setZoom(10);
				}
				// 指定住所に中心点を移動
				map.setCenter(new google.maps.LatLng(ido, keido));
				var f = document.getElementById("newBuildingMapForm");
				csel_addr=f.address.value;
				csel_build=f.buildingSearchName.value;
				csel_ido=ido;//alert(ido);
				csel_keido=keido;//alert(keido);

			}
			//2018/03/19 add↑↑↑

		</script>
	</head>
	<body onLoad="funcOnload()">
		<div id="wrapper">
			<c:import url="/WEB-INF/view/common/header.jsp" />
			<!-- 【タイトル】 -->
			<div id="page-wrapper">
				<div class="row">
					<div class="col-xs-12">
						<h1 class="page-header">建物検索</h1>
					</div>
					<!-- /.col-xs-12 -->
				</div>
				<!-- 【タイトル】 -->
				<s:form target="_self" styleId="newBuildingMapForm" styleClass="form-horizontal col-xs-12 col-xs-offset-0" method="post" action="/newBuildingMap/">
					<div class="row">
						<div class="col-xs-12">
							<div class="panel panel-primary">
								<div class="panel-heading">検索条件</div>
								<div class="panel-body">
									<div class="row">
										<div class="col-xs-12">
											<div class="form-group">
												<label class="col-xs-1 control-label select_label label-nowrap">建物名</label>
												<div class="col-xs-7">
													<html:text styleClass="form-control" property="buildingSearchName" />
												</div>
											</div>
									   </div>
										<div class="col-xs-12">
											<div class="form-group">
												<label class="col-xs-1 control-label select_label">住所</label>
												<div class="col-xs-10">
													<html:text styleClass="form-control" property="address" />
												</div>
											</div>
										</div>
										<div class="col-xs-12">
											<div class="form-group">
												<div class="col-xs-2 col-xs-offset-4 " style="">
													<input type="button" id="search" class="btn btn-success btn-block" value=" 検索 " />
												</div>
												<div class="col-xs-2">
													<input type="button" id="reset" class="btn btn-default btn-block" value="リセット">
												</div>
											</div>
										</div>
									</div>
									<!-- /.row -->
									<!-- 【検索条件】 -->
								</div>
							</div>
						</div>
					</div>

					<!-- 【地図】と【建物詳細】 -->
					<div id="table-area1" class="row">
						<!-- 【MAP】 -->
						<div class="col-xs-7" id="mapArea">
							<div class="panel panel-primary ">
								<div class="panel-heading heading-max">
									<div class="row">
										<div class="col-xs-3">建物MAP</div>
										<div class="col-xs-9 td_right">
											<c:if test="${mapFlg == '1' }">
												<a id="map-up-div"  href="javascript:funcMapUp()"><i class="fa fa-chevron-circle-right fa-white" aria-hidden="true"></i></a>
												<a id="map-down-div"  href="javascript:funcMapDown()"><i class="fa fa-chevron-circle-left fa-white" aria-hidden="true"></i></a>
											</c:if>
										</div>
									</div>
								</div>
								<div class="panel-body col-eq-height">
									<div id="map_canvas" style="width:100%;height:875px"></div>
								</div>
								<!-- /.panel-body -->
							</div>
							<!-- /.panel -->
						</div>
						<!-- /.col-xs-7 -->
						<!-- 【MAP】 -->

						<!-- 【建物詳細】 -->
						<div class="col-xs-5 " id="buildingData">
							<div class="panel panel-primary ">
								<div class="panel-heading heading-max">
									建物詳細
								</div>
								<div class="panel-body col-eq-height">

									<div class="form-group form-group-input">
										<label for="id" class="col-xs-2 alert alert-form-label">ビル名</label>
										<div class="col-xs-10 form-inline form-input-area">
											<html:text property="bdgBuildingName" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-2 alert alert-form-label">住所</label>
										<div class="col-xs-10 form-inline form-input-area">
											<html:text property="bdgAdress" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-2 alert alert-form-label">完成時期</label>
										<div class="col-xs-10 form-inline form-input-area">
											<html:text property="bdiCompletionDate" styleClass="form-control datepicker" />
										</div>
									</div>
                                    <div class="form-group form-group-input">
                                        <label for="id" class="col-xs-2 alert alert-form-label">顧客登録</label>
                                        <div class="col-xs-10 form-inline form-input-area">
                                            <div class="form-control" id="custUmu" onclick="return funcToCustomer();" style="cursor:pointer;valign:center;">―</div>
                                        </div>
                                            <html:hidden property="cmdOwner" />
                                            <html:hidden property="cmdAO" />
                                            <html:hidden property="cmdGC" />
                                            <html:hidden property="cmdSC" />
                                    </div>
<%--
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-2 alert alert-form-label">施主</label>
										<div class="col-xs-10 form-inline form-input-area">
											<html:text property="cmdOwner" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-2 alert alert-form-label">A/O</label>
										<div class="col-xs-10 form-inline form-input-area">
											<html:text property="cmdAO" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-2 alert alert-form-label">G/C</label>
										<div class="col-xs-10 form-inline form-input-area">
											<html:text property="cmdGC" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-2 alert alert-form-label">S/C</label>
										<div class="col-xs-10 form-inline form-input-area">
											<html:text property="cmdSC" styleClass="form-control" />
										</div>
									</div>
--%>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-2 alert alert-form-label">管理会社</label>
										<div class="col-xs-10 form-inline form-input-area">
											<html:text property="bdiManagementCompany" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">
											<a href="#" onclick="return funcToCommodity('01');">昇降機納入有無</a>
										</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text styleId="eleNonyu" styleClass="form-control phone-number-menu-new" property="eleNonyu" readonly ="true"  />
											<label class="alert alert-form-label">
												<a href="#" onclick="return funcToCommodity('01');">保守管理有無</a>
											</label>
											<html:text styleId="eleHosyu" styleClass="form-control phone-number-menu-new" property="eleHosyu" readonly ="true"  />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">
											<a href="#" onclick="return funcToCommodity('03');">電気設備納入有無</a>
										</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text styleId="powerNonyu" styleClass="form-control phone-number-menu-new" property="powerNonyu" readonly ="true"  />
											<label class="alert alert-form-label">
												<a href="#" onclick="return funcToCommodity('03');">保守管理有無</a>
											</label>
											<html:text styleId="powerHosyu" styleClass="form-control phone-number-menu-new" property="powerHosyu" readonly ="true"  />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">
											<a href="#" onclick="return funcToCommodity('02');">空調納入有無</a>
										</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text styleId="airNonyu" styleClass="form-control phone-number-menu-new" property="airNonyu" readonly ="true"  />
											<label class="alert alert-form-label">
												<a href="#" onclick="return funcToCommodity('02');">保守管理有無</a>
											</label>
											<html:text styleId="airHosyu" styleClass="form-control phone-number-menu-new" property="airHosyu" readonly ="true"  />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">
											<a href="#" onclick="return funcToCommodity('04');">照明制御納入有無</a>
										</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text styleId="illuNonyu" styleClass="form-control phone-number-menu-new" property="illuNonyu" readonly ="true"  />
											<label class="alert alert-form-label">
												<a href="#" onclick="return funcToCommodity('04');">保守管理有無</a>
											</label>
											<html:text styleId="illuHosyu" styleClass="form-control phone-number-menu-new" property="illuHosyu" readonly ="true"  />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">
											<a href="#" onclick="return funcToCommodity('05');">EMS納入有無</a>
										</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text styleId="emsNonyu" styleClass="form-control phone-number-menu-new" property="emsNonyu" readonly ="true"  />
											<label class="alert alert-form-label">
												<a href="#" onclick="return funcToCommodity('05');">保守管理有無</a>
											</label>
											<html:text styleId="emsHosyu" styleClass="form-control phone-number-menu-new" property="emsHosyu" readonly ="true"  />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">
											<a href="#" onclick="return funcToCommodity('06');">その他納入有無</a>
										</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text styleId="otherNonyu" styleClass="form-control phone-number-menu-new" property="otherNonyu" readonly ="true"  />
											<label class="alert alert-form-label">
												<a href="#" onclick="return funcToCommodity('06');">保守管理有無</a>
											</label>
											<html:text styleId="otherHosyu" styleClass="form-control phone-number-menu-new" property="otherHosyu" readonly ="true"  />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">（TDS）商材詳細</label>
										<div class="col-xs-9 form-inline">
										<p class="form-control-static" id="comDetail"></p>
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">（TELC）管理番号</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text property="bdgManagementNo" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">その他付帯情報</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text property="bdiSupplementaryInfo" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label class="col-xs-3 alert alert-form-label label-nowrap">東芝テナント有無</label>
										<div class="col-xs-2 label-nowrap">
											<label class="radio-inline label-nowrap">
											<html:radio property="bdiTenantFlg" value="1" />有り</label>
											<label class="radio-inline label-nowrap">
											<html:radio property="bdiTenantFlg" value="2" />無し</label>
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">昇降機保守契約先</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text property="cmdElevatorMainte" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">電気設備保守契約先</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text property="cmdPowerSupplyMainte" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">空調保守契約先</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text property="cmdAirConditionMainte" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">照明制御保守契約先</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text property="cmdIlluminationMainte" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">EMS保守契約先</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text property="cmdEmsMainte" styleClass="form-control" />
										</div>
									</div>
									<div class="form-group form-group-input">
										<label for="id" class="col-xs-3 alert alert-form-label">その他保守契約先</label>
										<div class="col-xs-9 form-inline form-input-area">
											<html:text property="cmdOtherMainte" styleClass="form-control" />
										</div>
									</div>

                                    <div class="form-group form-group-input">
                                        <label for="id" class="col-xs-3 alert alert-form-label">建物用途</label>
                                        <div class="col-xs-9 form-inline form-input-area">
                                            <html:select styleId="buildUse" styleClass="select form-control" property="buildUse">
                                                <html:optionsCollection property="buildUseList" value="key" label="value" />
                                            </html:select>
                                        </div>
                                    </div>
                                    <div class="form-group form-group-input">
                                        <label for="id" class="col-xs-3 alert alert-form-label">各社建物用途</label>
                                        <div class="col-xs-9 form-inline form-input-area">
	                                        <html:select styleId="buildUseComp" styleClass="select form-control" property="buildUseComp">
	                                            <html:optionsCollection property="buildUseCompList" value="key" label="value" />
	                                        </html:select>
                                        </div>
                                    </div>
									<div class="col-xs-4 col-xs-offset-4 for_br">
										<input type="button" id="btnInsert" class="btn btn-success btn-block" value="新規登録" />
									</div>
								</div>
							</div>
						</div>
					</div>
					<!-- 【地図】と【建物詳細】 -->

					<!-- Hidden -->
					<input type="hidden" name="height" value="" />	<!-- 高さ -->
					<html:hidden property="command"/>				<!-- コマンド -->
                    <html:hidden property="errorMessage"/>          <!-- エラーハンドリング対応 -->
                    <html:hidden property="InfoMessage"/>           <!--  -->
					<html:hidden property="mapFlg" />				<!-- 地図表示 -->
					<html:hidden property="styleFlg"/>				<!-- スタイルシート用フラグ -->
					<html:hidden property="preScreen"/>				<!-- 前画面 -->
					<html:hidden property="eleMakerCode"/>			<!-- 昇降機メーカーコード -->
					<html:hidden property="eleSpecifications"/>		<!-- 昇降機仕様・数量 -->
					<html:hidden property="eleAgrDateFrom"/>		<!-- 昇降機契約期間From -->
					<html:hidden property="eleAgrDateTo"/>			<!-- 昇降機契約期間To -->
					<html:hidden property="airMakerCode"/>			<!-- 空調メーカーコード -->
					<html:hidden property="airSpecifications"/>		<!-- 空調仕様・数量 -->
					<html:hidden property="airAgrDateFrom"/>		<!-- 空調契約期間From -->
					<html:hidden property="airAgrDateTo"/>			<!-- 空調契約期間To -->
					<html:hidden property="powerMakerCode"/>		<!-- 電気メーカーコード -->
					<html:hidden property="powerSpecifications"/>	<!-- 電気仕様・数量 -->
					<html:hidden property="powerAgrDateFrom"/>		<!-- 電気契約期間From -->
					<html:hidden property="powerAgrDateTo"/>		<!-- 電気契約期間To -->
					<html:hidden property="illuMakerCode"/>			<!-- 照明メーカーコード -->
					<html:hidden property="illuSpecifications"/>	<!-- 照明仕様・数量 -->
					<html:hidden property="illuAgrDateFrom"/>		<!-- 照明契約期間From -->
					<html:hidden property="illuAgrDateTo"/>			<!-- 照明契約期間To -->
					<html:hidden property="emsMakerCode"/>			<!-- EMSメーカーコード -->
					<html:hidden property="emsSpecifications"/>		<!-- EMS仕様・数量 -->
					<html:hidden property="emsAgrDateFrom"/>		<!-- EMS契約期間From -->
					<html:hidden property="emsAgrDateTo"/>			<!-- EMS契約期間To -->
					<html:hidden property="otherMakerCode"/>		<!-- その他メーカーコード -->
					<html:hidden property="otherSpecifications"/>	<!-- その他仕様・数量 -->
					<html:hidden property="otherAgrDateFrom"/>		<!-- その他契約期間From -->
					<html:hidden property="otherAgrDateTo"/>		<!-- その他契約期間To -->
					<html:hidden property="eleComInsFlg"/>			<!-- 昇降機商材登録要否 -->
					<html:hidden property="airComInsFlg"/>			<!-- 空調商材登録要否 -->
					<html:hidden property="powerComInsFlg"/>		<!-- 電気商材登録要否 -->
					<html:hidden property="illuComInsFlg"/>			<!-- 照明商材登録要否 -->
					<html:hidden property="emsComInsFlg"/>			<!-- EMS商材登録要否 -->
					<html:hidden property="otherComInsFlg"/>		<!-- その他商材登録要否 -->
					<html:hidden property="detailList"/>			<!-- 商材詳細 -->

					<html:hidden property="bdgLatitude"/>			<!-- 緯度 -->
					<html:hidden property="bdgLongitude"/>			<!-- 経度 -->

					<html:hidden property="ido"/><!-- 拠点からの距離(緯度) -->
					<html:hidden property="keido"/><!-- 拠点からの距離(経度) -->
					<html:hidden property="preIdo"/>
					<html:hidden property="preKeido"/>

                    <html:hidden property="readOnlyFlg"/>

				</s:form>
			</div>
		</div>
	</body>
</html>