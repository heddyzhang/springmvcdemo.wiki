	/**
	 *  Excelファイルダウンロード（物件会議用のダウンロード機能）<br>
	 *  @return view()
	 *  @throws exception
	 */
	@Execute(validator = false)
	public String excelFileDownloadBukenKaigi() throws Exception{

		FileInputStream is = null;
		String filePath = "";
		String fileName = "TargetBukenKaigiList.xlsx";
		Workbook wb = null;
		int formatRowIdx = 2; // データ部は全て3行目のフォーマットを使用

		try {
			List<BukenKaigiEntity> dataList = new ArrayList<BukenKaigiEntity>();
			String tarSeq = targetListForm.tarSeq;

			// 物件会議用データを検索
			dataList = targetListService.searchBukenkaigiDownload(tarSeq);

			// テンプレートファイル読込
			ServletContext application = httpServletRequest.getSession()
					.getServletContext();
			filePath = application.getRealPath("/WEB-INF/data/" + fileName);

			File f = new File(filePath);
			if (!f.exists()) { // ファイルやディレクトリがあるか調べる
				throw new FileNotFoundException();
			}

			is = new FileInputStream(filePath);
			wb = WorkbookFactory.create(is);

			// データテンプレートの確認
			Sheet formatSheet = wb.getSheet("活動一覧");

			Row formatRow = formatSheet.getRow(formatRowIdx);


		} catch (FileNotFoundException e) {
			e.printStackTrace();
			ResponseUtil.getResponse().reset();
			ResponseUtil.getResponse().setStatus(
					HttpServletResponse.SC_INTERNAL_SERVER_ERROR);
			System.out.println("データファイルが存在しませんでした。");

		} catch (IOException e) {
			e.printStackTrace();
			ResponseUtil.getResponse().reset();
			ResponseUtil.getResponse().setStatus(HttpServletResponse.SC_INTERNAL_SERVER_ERROR);
			System.out.println("EXCELデータの取込に失敗しました。");

		} catch (Exception e) {
			e.printStackTrace();
			ResponseUtil.getResponse().reset();
			ResponseUtil.getResponse().setStatus(HttpServletResponse.SC_INTERNAL_SERVER_ERROR);
			System.out.println(e.getLocalizedMessage());
			System.out.println("処理が失敗しました。");

		} finally {
			try {
				if (is != null) {
					is.close();
				}
				wb.close();
			} catch (IOException e) {
				throw e;
			}
		}

		return null;
	}

package jp.co.toshiba.cs.mainte.entity;

import java.io.Serializable;
import java.math.BigDecimal;

import javax.persistence.Column;
import javax.persistence.Entity;

@Entity
public class BukenKaigiEntity implements Serializable {

	private static final long serialVersionUID = 1L;

    /** ターゲットリスト名 */
    @Column(name = "TAR_TITLE")
    public String tarTitle;

    /** TAR_SEQ */
    @Column(name="TAR_SEQ")
    public BigDecimal tarSeq;

	/** 建物ID */
    @Column(name="BDG_BUILDING_ID ")
    public String buildingId;

	/** 建物名 */
    @Column(name="BDG_BUILDING_NAME")
    public String buildingName;

    /** 住所 */
    @Column(name="BDG_ADDRESS")
    public String address;

	/** ターゲットリスト脈用 */
	@Column(name = "TAB_HOPE_FLG")
	public String hopeFlg;

	/** ターゲットリスト概要 */
	@Column(name = "TAB_OVERVIEW")
	public String tabOverView;

    /** 担当者 */
    @Column(name="ACH_RESPONSIBLE")
    public String responsible;

    /** 対応時期FROM */
    @Column(name="ACH_COMP_PERIOD_FROM")
    public String from;

    /** 概要 */
    @Column(name="ACH_OVERVIEW")
    public String overView;
}
