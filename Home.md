package jp.co.dnp.pssgw.payment.core.db.entity.tenant;

import java.util.Date;

import javax.persistence.Access;
import javax.persistence.AccessType;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.FetchType;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.JoinColumn;
import javax.persistence.ManyToOne;
import javax.persistence.SequenceGenerator;
import javax.persistence.Table;
import javax.persistence.Temporal;
import javax.persistence.TemporalType;

import jp.co.dnp.pssgw.payment.core.db.entity.BaseEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.AffiliatedCardEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditCardCoEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.TerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.UserEntity;

/**
 * <p>
 * 対面取引履歴 エンティティ.
 * (transaction系)
 * </p>
 */
@Entity
@Table(name = "REAL_DEAL_HISTORY_TBL")
@Access(AccessType.FIELD)
public class RealDealHistoryEntity extends BaseEntity {

    /**
     * (SYS)対面取引履歴UID.
     */
    @Id
    @Column(name = "REAL_DEAL_HISTORY_UID")
    @GeneratedValue(strategy = GenerationType.AUTO, generator = "SEQ_REAL_DEAL_HISTORY_UID")
    @SequenceGenerator(name = "SEQ_REAL_DEAL_HISTORY_UID",
        sequenceName = "COMMON.SEQ_REAL_DEAL_HISTORY_UID", allocationSize = 1)
    private long realDealHistoryUid;

    /**
     * 端末識別番号(TID).
     */
    @Column(name = "TERMINAL_ID_NO_TID")
    private String terminalIdNoTid;

    /**
     * 端末送信時刻.
     */
    @Column(name = "TERMINAL_SEND_DATE")
    @Temporal(TemporalType.TIMESTAMP)
    private Date terminalSendDate;

    /**
     * 会員番号.
     */
    @Column(name = "MEMBER_NO")
    private Long memberNo;

    /**
     * 取引金額（要求）.
     */
    @Column(name = "DEAL_AMOUNT_REQUEST")
    private Integer dealAmountRequest;

    /**
     * 有効期限.
     */
    @Column(name = "EXPIRATION_DATE")
    private String expirationDate;

    /**
     * POSデータコード.
     */
    @Column(name = "POS_DATA_CD")
    private String posDataCd;

    /**
     * 国内使用予約域－端末処理通番.
     */
    @Column(name = "DOMESTIC_TERMINAL_SERIAL_NO")
    private String domesticTerminalSerialNo;

    /**
     * 国内使用予約域－税・その他.
     */
    @Column(name = "DOMESTIC_TAX_OTHER")
    private String domesticTaxOther;

    /**
     * 国内使用予約域－承認番号.
     */
    @Column(name = "DOMESTIC_AUTHORIZATION_NO")
    private String domesticAuthorizationNo;

    /**
     * 国内使用予約域－伝票番号.
     */
    @Column(name = "DOMESTIC_PAYMENT_NO")
    private String domesticPaymentNo;

    /**
     * 国内使用予約域－支払方法（分割回数）.
     */
    @Column(name = "DOMESTIC_PAY_INSTALLMENT_CNT")
    private Integer domesticPayInstallmentCnt;

    /**
     * 国内使用予約域－支払方法（支払開始月）.
     */
    @Column(name = "DOMESTIC_PAY_START_MONTH")
    private Integer domesticPayStartMonth;

    /**
     * 国内仕様予約域－ボーナス回数.
     */
    @Column(name = "DOMESTIC_BONUS_TIMES")
    private Integer domesticBonusTimes;

    /**
     * 国内使用予約域－ボーナス月1.
     */
    @Column(name = "DOMESTIC_BONUS_MONTH1")
    private Integer domesticBonusMonth1;

    /**
     * 国内使用予約域－ボーナス月2.
     */
    @Column(name = "DOMESTIC_BONUS_MONTH2")
    private Integer domesticBonusMonth2;

    /**
     * 国内使用予約域－ボーナス月3.
     */
    @Column(name = "DOMESTIC_BONUS_MONTH3")
    private Integer domesticBonusMonth3;

    /**
     * 国内使用予約域－ボーナス月4.
     */
    @Column(name = "DOMESTIC_BONUS_MONTH4")
    private Integer domesticBonusMonth4;

    /**
     * 国内使用予約域－ボーナス月5.
     */
    @Column(name = "DOMESTIC_BONUS_MONTH5")
    private Integer domesticBonusMonth5;

    /**
     * 国内使用予約域－ボーナス月6.
     */
    @Column(name = "DOMESTIC_BONUS_MONTH6")
    private Integer domesticBonusMonth6;

    /**
     * 国内使用予約域－初回金額/分割金額1/ボーナス金額1.
     */
    @Column(name = "DOMESTIC_AMOUNT1")
    private Integer domesticAmount1;

    /**
     * 国内使用予約域－支払金額2/ボーナス金額2.
     */
    @Column(name = "DOMESTIC_AMOUNT2")
    private Integer domesticAmount2;

    /**
     * 国内使用予約域－支払金額3/ボーナス金額3.
     */
    @Column(name = "DOMESTIC_AMOUNT3")
    private Integer domesticAmount3;

    /**
     * 国内使用予約域－支払金額4/ボーナス金額4.
     */
    @Column(name = "DOMESTIC_AMOUNT4")
    private Integer domesticAmount4;

    /**
     * 国内使用予約域－支払金額5/ボーナス金額5.
     */
    @Column(name = "DOMESTIC_AMOUNT5")
    private Integer domesticAmount5;

    /**
     * 国内使用予約域－支払金額6/ボーナス金額6.
     */
    @Column(name = "DOMESTIC_AMOUNT6")
    private Integer domesticAmount6;

    /**
     * オフ/オン区分.
     */
    @Column(name = "OFF_ON_TYPE")
    private String offOnType;

    /**
     * POSエントリーモード.
     */
    @Column(name = "POS_ENTRY_MODE")
    private String posEntryMode;

    /**
     * チップ・コンディションコード.
     */
    @Column(name = "CHIP_CONDITION_CODE")
    private String chipConditionCode;

    /**
     * 強制オンライン.
     */
    @Column(name = "FORCED_ONLINE")
    private String forcedOnline;

    /**
     * 強制承認.
     */
    @Column(name = "FORCED_APPROVAL")
    private String forcedApproval;

    /**
     * 処理レベル.
     */
    @Column(name = "TRANSACTION_LEVEL")
    private String transactionLevel;

    /**
     * ブランド識別.
     */
    @Column(name = "BLAND_IDENTIFICATION")
    private String blandIdentification;

    /**
     * 決済連動用ユニーク番号.
     */
    @Column(name = "PAY_LINK_UNIQUE_NO")
    private String payLinkUniqueNo;

    /**
     * POS番号.
     */
    @Column(name = "POS_NO")
    private String posNo;

    /**
     * POSレシート番号.
     */
    @Column(name = "POS_RECEIPT_NO")
    private String posReceiptNo;

    /**
     * 予備（要求）.
     */
    @Column(name = "RESERVE_REQUEST")
    private String reserveRequest;

    /**
     * 業務コード.
     */
    @Column(name = "BIZ_CD")
    private Integer bizCd;

    /**
     * 被仕向会社コード（加盟店契約会社コード）.
     */
    @Column(name = "DST_CO_CD_MEM_STORE_CO_CD")
    private String dstCoCdMemStoreCoCd;

    /**
     * プロセシングコード.
     */
    @Column(name = "PROCESSING_CD")
    private String processingCd;

    /**
     * 現地取引日時（取引日時）.
     */
    @Column(name = "LOCAL_DEAL_DATE_DEAL_DATE")
    @Temporal(TemporalType.TIMESTAMP)
    private Date localDealDateDealDate;

    /**
     * 収集日.
     */
    @Column(name = "COLLECTION_DATE")
    private String collectionDate;

    /**
     * 商品コード.
     */
    @Column(name = "ITEM_CD")
    private String itemCd;

    /**
     * ファンクションコード.
     */
    @Column(name = "FUNCTION_CD")
    private Integer functionCd;

    /**
     * 加盟店業種コード.
     */
    @Column(name = "MEMBER_STORE_CATEGORY_CD")
    private String memberStoreCategoryCd;

    /**
     * 加盟店会社コード.
     */
    @Column(name = "MEMBER_STORE_COMPANY_CD")
    private String memberStoreCompanyCd;

    /**
     * 加盟店端末番号.
     */
    @Column(name = "MEMBER_STORE_TERMINAL_NO")
    private String memberStoreTerminalNo;

    /**
     * 加盟店番号.
     */
    @Column(name = "MEMBER_STORE_NO")
    private String memberStoreNo;

    /**
     * ICカード関連データ長.
     */
    @Column(name = "IC_CREDIT_CARD_RELATED_SIZE")
    private Integer icCreditCardRelatedSize;

    /**
     * ICカード関連データ.
     */
    @Column(name = "IC_CREDIT_CARD_RELATED_DATA")
    private Byte[] icCreditCardRelatedData;

    /**
     * オリジナルデータエレメント.
     */
    @Column(name = "ORIGINAL_DATA_ELEMENT")
    private String originalDataElement;

    /**
     * 国内使用予約域－端末識別番号.
     */
    @Column(name = "DOMESTIC_TERMINAL_ID_NO")
    private String domesticTerminalIdNo;

    /**
     * カードネット拡張使用域－取消用元取引銀聯番号（C03）.
     */
    @Column(name = "CARDNET_REV_GINREN_NO")
    private String cardnetRevGinrenNo;

    /**
     * カードネット拡張使用域－取消用元取引銀聯処理日時（C04).
     */
    @Column(name = "CARDNET_REV_GINREN_PROC_DATE")
    private String cardnetRevGinrenProcDate;

    /**
     * カードネット拡張使用域－取消用元取引承認番号（C05）.
     */
    @Column(name = "CARDNET_REV_GINREN_AUTH_NO")
    private String cardnetRevGinrenAuthNo;

    /**
     * レスポンスコード.
     */
    @Column(name = "RESPONSE_CD")
    private String responseCd;

    /**
     * アクションコード.
     */
    @Column(name = "ACTION_CD")
    private Integer actionCd;

    /**
     * 取引金額（応答）.
     */
    @Column(name = "DEAL_AMOUNT_RESPONSE")
    private Integer dealAmountResponse;

    /**
     * システムトレースオーディトナンバ.
     */
    @Column(name = "SYSTEMS_TRACE_AUDIT_NUMBER")
    private String systemsTraceAuditNumber;

    /**
     * 精査日.
     */
    @Column(name = "CHECK_DAY")
    private String checkDay;

    /**
     * リトリーバルリファレンスナンバ.
     */
    @Column(name = "RETRIEVAL_REF_NUMBER")
    private String retrievalRefNumber;

    /**
     * 承認コード.
     */
    @Column(name = "AUTHORIZATION_CD")
    private String authorizationCd;

    /**
     * アクションコード（JCN）.
     */
    @Column(name = "ACTION_CD_JCN")
    private Integer actionCdJcn;

    /**
     * 国内レスポンスコード.
     */
    @Column(name = "DOMESTIC_RESPONSE_CD")
    private String domesticResponseCd;

    /**
     * オーソリ判定センターID.
     */
    @Column(name = "AUTHORI_DECISION_CENTER_ID")
    private String authoriDecisionCenterId;

    /**
     * 個社使用予約域.
     */
    @Column(name = "COMPANY_USE_RESERVE_AREA")
    private String companyUseReserveArea;

    /**
     * 結果コード.
     */
    @Column(name = "RESULT_CD")
    private String resultCd;

    /**
     * レジクーポン企画番号.
     */
    @Column(name = "COUPON_PROMOTION_NO")
    private String couponPromotionNo;

    /**
     * 予備（応答）.
     */
    @Column(name = "RESERVE_RESPONSE")
    private String reserveResponse;

    /**
     * 取引結果種別.
     */
    @Column(name = "DEAL_RESULT_TYPE")
    private boolean dealResultType;

    /**
     * 加盟店名称.
     */
    @Column(name = "MEMBER_STORE_NAME")
    private String memberStoreName;

    /**
     * 加盟店名称（カナ）.
     */
    @Column(name = "MEMBER_STORE_NAME_KANA")
    private String memberStoreNameKana;

    /**
     * 元取引対面取引履歴UID.
     */
    @Column(name = "ORIGINAL_REAL_DEAL_HIST_UID")
    private Long originalRealDealHistUid;

    /**
     * 所属ID.
     */
    @Column(name = "DEPARTMENT_ID")
    private String dptId;

    /**
     * 店舗ID.
     */
    @Column(name = "STORE_ID")
    private String storeId;

    /**
     * 端末ID.
     */
    @Column(name = "TERMINAL_ID")
    private String terminalId;

    /**
     * 端末処理通番.
     */
    @Column(name = "TERMINAL_SERIAL_NO")
    private String terminalSerialNo;

    /**
     * カード番号（暗号化）.
     */
    @Column(name = "CARD_NO_ENCRYPTION")
    private String cardNoEncryption;

    /**
     * カード番号（マスク）.
     */
    @Column(name = "CARD_NO_MASK")
    private String cardNoMask;

    /**
     * カード番号（下4桁）.
     */
    @Column(name = "CARD_NO_LAST_4DIGITS")
    private String cardNoLast4digits;

    /**
     * 提携カードフラグ.
     */
    @Column(name = "AFFILIATED_CARD_FLG")
    private Boolean affiliatedCardFlg;

    /**
     * 管理画面表示フラグ.
     */
    @Column(name = "OPERATION_DISPLAY_FLG")
    private Boolean operationDisplayFlg;

    /**
     * 未伝送フラグ.
     */
    @Column(name = "UNTRANSMITTED_FLG")
    private Boolean untransmittedFlg;

    /**
     * 端末出力データ.
     */
    @Column(name = "TERMINAL_OUTPUT_DATA")
    private Byte[] terminalOutputData;

    /**
     * レジクーポン発行フラグ.
     */
    @Column(name = "COUPON_REPORT_FLG")
    private Boolean couponReportFlg;

    /**
     * レジクーポン企画番号1.
     */
    @Column(name = "COUPON_PROMOTION_NO_1")
    private String couponPromotionNo1;

    /**
     * レジクーポン企画番号2.
     */
    @Column(name = "COUPON_PROMOTION_NO_2")
    private String couponPromotionNo2;

    /**
     * レジクーポン企画番号3.
     */
    @Column(name = "COUPON_PROMOTION_NO_3")
    private String couponPromotionNo3;

    /**
     * レジクーポン企画番号4.
     */
    @Column(name = "COUPON_PROMOTION_NO_4")
    private String couponPromotionNo4;

    /**
     * レジクーポン企画番号5.
     */
    @Column(name = "COUPON_PROMOTION_NO_5")
    private String couponPromotionNo5;

    /**
     * レジクーポン企画番号6.
     */
    @Column(name = "COUPON_PROMOTION_NO_6")
    private String couponPromotionNo6;

    /**
     * レジクーポン企画番号7.
     */
    @Column(name = "COUPON_PROMOTION_NO_7")
    private String couponPromotionNo7;

    /**
     * レジクーポン企画番号8.
     */
    @Column(name = "COUPON_PROMOTION_NO_8")
    private String couponPromotionNo8;

    /**
     * レジクーポン企画番号9.
     */
    @Column(name = "COUPON_PROMOTION_NO_9")
    private String couponPromotionNo9;

    /**
     * レジクーポン企画番号10.
     */
    @Column(name = "COUPON_PROMOTION_NO_10")
    private String couponPromotionNo10;

    /**
     * 所属選択肢名1.
     */
    @Column(name = "DPT_SELECT_ITEM_NAME_1")
    private String dptSelectItemName1;

    /**
     * 所属選択肢名2.
     */
    @Column(name = "DPT_SELECT_ITEM_NAME_2")
    private String dptSelectItemName2;

    /**
     * 店舗選択肢名1.
     */
    @Column(name = "STORE_SELECT_ITEM_NAME_1")
    private String storeSelectItemName1;

    /**
     * 店舗選択肢名2.
     */
    @Column(name = "STORE_SELECT_ITEM_NAME_2")
    private String storeSelectItemName2;

    /**
     * 端末選択肢名1.
     */
    @Column(name = "TERMINAL_SELECT_ITEM_NAME_1")
    private String terminalSelectItemName1;

    /**
     * 端末選択肢名2.
     */
    @Column(name = "TERMINAL_SELECT_ITEM_NAME_2")
    private String terminalSelectItemName2;

    /**
     * 要求取消フラグ.
     */
    @Column(name = "REVOKE_FLG")
    private Boolean revokeFlg;

    /**
     * IC対応端末区分.
     */
    @Column(name = "IC_TERMINAL_TYPE")
    private String icTerminalType;

    /**
     * CAPS送信済フラグ.
     */
    @Column(name = "CAPS_SENT_FLG")
    private Boolean capsSentFlg;

    /**
     * 決済手段UID.
     */
    @Column(name = "PAYMENT_WAY_UID")
    private Integer paymentWayUid;

    /**
     * 決済種別UID.
     */
    @Column(name = "PAYMENT_TYPE_UID")
    private Integer paymentTypeUid;

    /**
     * 取引結果状態UID.
     */
    @Column(name = "DEAL_RESULT_STATUS_UID")
    private Integer dealResultStatusUid;

    /**
     * 売上ファイル状態UID.
     */
    @Column(name = "CAP_FILE_STATUS_UID")
    private Integer capFileStatusUid;

    /**
     * 売上ファイル送信状態UID.
     */
    @Column(name = "CAP_FILE_EXPORT_STATUS_UID")
    private Integer capFileExportStatusUid;

    /**
     * 支払区分UID.
     */
    @Column(name = "CREDIT_PAYMENT_TYPE_UID")
    private Integer creditPaymentTypeUid;

    /**
     * 対面取引状態UID.
     */
    @Column(name = "REAL_DEAL_STATUS_UID")
    private Integer realDealStatusUid;

    /**
     * 取引種別UID.
     */
    @Column(name = "DEAL_TYPE_UID")
    private Integer dealTypeUid;

    /**
     * 操作種別UID.
     */
    @Column(name = "OPERATE_TYPE_UID")
    private Integer operateTypeUid;

    /**
     * カード会社UID.
     */
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "CREDIT_CARD_CO_UID")
    private CreditCardCoEntity creditCardCoEntity;

    /**
     * 提携カードUID.
     */
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "AFFILIATED_CARD_UID")
    private AffiliatedCardEntity affiliatedCardEntity;

    /**
     * 端末UID.
     */
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "TERMINAL_UID")
    private TerminalEntity terminalEntity;

    /**
     * 対面取引UID.
     */
    @Column(name = "REAL_DEAL_UID")
    private Long realDealUid;

    /**
     * （SYS）登録日時.
     */
    @Column(name = "REGISTERED_DATE")
    @Temporal(TemporalType.TIMESTAMP)
    private Date registeredDate;

    /**
     * （SYS）登録ユーザUID.
     */
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "REGISTER_USER_UID")
    private UserEntity registerUserEntity;

    /**
     * （SYS）更新日時.
     */
    @Column(name = "MODIFIED_DATE")
    @Temporal(TemporalType.TIMESTAMP)
    private Date modifiedDate;

    /**
     * （SYS）更新ユーザUID.
     */
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "MODIFY_USER_UID")
    private UserEntity modifyUserEntity;

    /**
     * <p>
     * Hibernate 用引数なしコンストラクタ.
     * </p>
     */
    public RealDealHistoryEntity() {
    }

    /**
     * (SYS)対面取引履歴UIDを取得します。
     *
     * @return (SYS)対面取引履歴UID
     */
    public long getRealDealHistoryUid() {
        return realDealHistoryUid;
    }

    /**
     * (SYS)対面取引履歴UIDを設定します。
     *
     * @param realDealHistoryUid (SYS)対面取引履歴UID
     */
    public void setRealDealHistoryUid(long realDealHistoryUid) {
        this.realDealHistoryUid = realDealHistoryUid;
    }

    /**
     * 端末識別番号(TID)を取得します。
     *
     * @return 端末識別番号(TID)
     */
    public String getTerminalIdNoTid() {
        return terminalIdNoTid;
    }

    /**
     * 端末識別番号(TID)を設定します。
     *
     * @param terminalIdNoTid 端末識別番号(TID)
     */
    public void setTerminalIdNoTid(String terminalIdNoTid) {
        this.terminalIdNoTid = terminalIdNoTid;
    }

    /**
     * 端末送信時刻端末送信時刻を取得します。
     *
     * @return 端末送信時刻端末送信時刻
     */
    public Date getTerminalSendDate() {
        if (terminalSendDate == null) {
            return null;
        } else {
            return new Date(terminalSendDate.getTime());
        }
    }

    /**
     * 端末送信時刻を設定します。
     *
     * @param terminalSendDate 端末送信時刻
     */
    public void setTerminalSendDate(Date terminalSendDate) {
        if (terminalSendDate == null) {
            this.terminalSendDate = null;
        } else {
            this.terminalSendDate = new Date(terminalSendDate.getTime());
        }
    }

    /**
     * 会員番号を取得します。
     *
     * @return 会員番号
     */
    public Long getMemberNo() {
        return memberNo;
    }

    /**
     * 会員番号を設定します。
     *
     * @param memberNo 会員番号
     */
    public void setMemberNo(Long memberNo) {
        this.memberNo = memberNo;
    }

    /**
     * 取引金額（要求）を取得します。
     *
     * @return 取引金額（要求）
     */
    public Integer getDealAmountRequest() {
        return dealAmountRequest;
    }

    /**
     * 取引金額（要求）を設定します。
     *
     * @param dealAmountRequest 取引金額（要求）
     */
    public void setDealAmountRequest(Integer dealAmountRequest) {
        this.dealAmountRequest = dealAmountRequest;
    }

    /**
     * 有効期限を取得します。
     *
     * @return 有効期限
     */
    public String getExpirationDate() {
        return expirationDate;
    }

    /**
     * 有効期限を設定します。
     *
     * @param expirationDate 有効期限
     */
    public void setExpirationDate(String expirationDate) {
        this.expirationDate = expirationDate;
    }

    /**
     * POSデータコードを取得します。
     *
     * @return POSデータコード
     */
    public String getPosDataCd() {
        return posDataCd;
    }

    /**
     * POSデータコードを設定します。
     *
     * @param posDataCd POSデータコード
     */
    public void setPosDataCd(String posDataCd) {
        this.posDataCd = posDataCd;
    }

    /**
     * 国内使用予約域－端末処理通番を取得します。
     *
     * @return 国内使用予約域－端末処理通番
     */
    public String getDomesticTerminalSerialNo() {
        return domesticTerminalSerialNo;
    }

    /**
     * 国内使用予約域－端末処理通番を設定します。
     *
     * @param domesticTerminalSerialNo 国内使用予約域－端末処理通番
     */
    public void setDomesticTerminalSerialNo(String domesticTerminalSerialNo) {
        this.domesticTerminalSerialNo = domesticTerminalSerialNo;
    }

    /**
     * 国内使用予約域－税・その他を取得します。
     *
     * @return 国内使用予約域－税・その他
     */
    public String getDomesticTaxOther() {
        return domesticTaxOther;
    }

    /**
     * 国内使用予約域－税・その他を設定します。
     *
     * @param domesticTaxOther 国内使用予約域－税・その他
     */
    public void setDomesticTaxOther(String domesticTaxOther) {
        this.domesticTaxOther = domesticTaxOther;
    }

    /**
     * 国内使用予約域－承認番号を取得します。
     *
     * @return 国内使用予約域－承認番号
     */
    public String getDomesticAuthorizationNo() {
        return domesticAuthorizationNo;
    }

    /**
     * 国内使用予約域－承認番号を設定します。
     *
     * @param domesticAuthorizationNo 国内使用予約域－承認番号
     */
    public void setDomesticAuthorizationNo(String domesticAuthorizationNo) {
        this.domesticAuthorizationNo = domesticAuthorizationNo;
    }

    /**
     * 国内使用予約域－伝票番号を取得します。
     *
     * @return 国内使用予約域－伝票番号
     */
    public String getDomesticPaymentNo() {
        return domesticPaymentNo;
    }

    /**
     * 国内使用予約域－伝票番号を設定します。
     *
     * @param domesticPaymentNo 国内使用予約域－伝票番号
     */
    public void setDomesticPaymentNo(String domesticPaymentNo) {
        this.domesticPaymentNo = domesticPaymentNo;
    }

    /**
     * 国内使用予約域－支払方法（分割回数）を取得します。
     *
     * @return 国内使用予約域－支払方法（分割回数）
     */
    public Integer getDomesticPayInstallmentCnt() {
        return domesticPayInstallmentCnt;
    }

    /**
     * 国内使用予約域－支払方法（分割回数）を設定します。
     *
     * @param domesticPayInstallmentCnt 国内使用予約域－支払方法（分割回数）
     */
    public void setDomesticPayInstallmentCnt(Integer domesticPayInstallmentCnt) {
        this.domesticPayInstallmentCnt = domesticPayInstallmentCnt;
    }

    /**
     * 国内使用予約域－支払方法（支払開始月）を取得します。
     *
     * @return 国内使用予約域－支払方法（支払開始月）
     */
    public Integer getDomesticPayStartMonth() {
        return domesticPayStartMonth;
    }

    /**
     * 国内使用予約域－支払方法（支払開始月）を設定します。
     *
     * @param domesticPayStartMonth 国内使用予約域－支払方法（支払開始月）
     */
    public void setDomesticPayStartMonth(Integer domesticPayStartMonth) {
        this.domesticPayStartMonth = domesticPayStartMonth;
    }

    /**
     * 国内仕様予約域－ボーナス回数を取得します。
     *
     * @return 国内仕様予約域－ボーナス回数
     */
    public Integer getDomesticBonusTimes() {
        return domesticBonusTimes;
    }

    /**
     * 国内仕様予約域－ボーナス回数を設定します。
     *
     * @param domesticBonusTimes 国内仕様予約域－ボーナス回数
     */
    public void setDomesticBonusTimes(Integer domesticBonusTimes) {
        this.domesticBonusTimes = domesticBonusTimes;
    }

    /**
     * 国内使用予約域－ボーナス月1を取得します。
     *
     * @return 国内使用予約域－ボーナス月1
     */
    public Integer getDomesticBonusMonth1() {
        return domesticBonusMonth1;
    }

    /**
     * 国内使用予約域－ボーナス月1を設定します。
     *
     * @param domesticBonusMonth1 国内使用予約域－ボーナス月1
     */
    public void setDomesticBonusMonth1(Integer domesticBonusMonth1) {
        this.domesticBonusMonth1 = domesticBonusMonth1;
    }

    /**
     * 国内使用予約域－ボーナス月2を取得します。
     *
     * @return 国内使用予約域－ボーナス月2
     */
    public Integer getDomesticBonusMonth2() {
        return domesticBonusMonth2;
    }

    /**
     * 国内使用予約域－ボーナス月2を設定します。
     *
     * @param domesticBonusMonth2 国内使用予約域－ボーナス月2
     */
    public void setDomesticBonusMonth2(Integer domesticBonusMonth2) {
        this.domesticBonusMonth2 = domesticBonusMonth2;
    }

    /**
     * 国内使用予約域－ボーナス月3を取得します。
     *
     * @return 国内使用予約域－ボーナス月3
     */
    public Integer getDomesticBonusMonth3() {
        return domesticBonusMonth3;
    }

    /**
     * 国内使用予約域－ボーナス月3を設定します。
     *
     * @param domesticBonusMonth3 国内使用予約域－ボーナス月3
     */
    public void setDomesticBonusMonth3(Integer domesticBonusMonth3) {
        this.domesticBonusMonth3 = domesticBonusMonth3;
    }

    /**
     * 国内使用予約域－ボーナス月4を取得します。
     *
     * @return 国内使用予約域－ボーナス月4
     */
    public Integer getDomesticBonusMonth4() {
        return domesticBonusMonth4;
    }

    /**
     * 国内使用予約域－ボーナス月4を設定します。
     *
     * @param domesticBonusMonth4 国内使用予約域－ボーナス月4
     */
    public void setDomesticBonusMonth4(Integer domesticBonusMonth4) {
        this.domesticBonusMonth4 = domesticBonusMonth4;
    }

    /**
     * 国内使用予約域－ボーナス月5を取得します。
     *
     * @return 国内使用予約域－ボーナス月5
     */
    public Integer getDomesticBonusMonth5() {
        return domesticBonusMonth5;
    }

    /**
     * 国内使用予約域－ボーナス月5を設定します。
     *
     * @param domesticBonusMonth5 国内使用予約域－ボーナス月5
     */
    public void setDomesticBonusMonth5(Integer domesticBonusMonth5) {
        this.domesticBonusMonth5 = domesticBonusMonth5;
    }

    /**
     * 国内使用予約域－ボーナス月6を取得します。
     *
     * @return 国内使用予約域－ボーナス月6
     */
    public Integer getDomesticBonusMonth6() {
        return domesticBonusMonth6;
    }

    /**
     * 国内使用予約域－ボーナス月6を設定します。
     *
     * @param domesticBonusMonth6 国内使用予約域－ボーナス月6
     */
    public void setDomesticBonusMonth6(Integer domesticBonusMonth6) {
        this.domesticBonusMonth6 = domesticBonusMonth6;
    }

    /**
     * 国内使用予約域－初回金額/分割金額1/ボーナス金額1を取得します。
     *
     * @return 国内使用予約域－初回金額/分割金額1/ボーナス金額1
     */
    public Integer getDomesticAmount1() {
        return domesticAmount1;
    }

    /**
     * 国内使用予約域－初回金額/分割金額1/ボーナス金額1を設定します。
     *
     * @param domesticAmount1 国内使用予約域－初回金額/分割金額1/ボーナス金額1
     */
    public void setDomesticAmount1(Integer domesticAmount1) {
        this.domesticAmount1 = domesticAmount1;
    }

    /**
     * 国内使用予約域－支払金額2/ボーナス金額2を取得します。
     *
     * @return 国内使用予約域－支払金額2/ボーナス金額2
     */
    public Integer getDomesticAmount2() {
        return domesticAmount2;
    }

    /**
     * 国内使用予約域－支払金額2/ボーナス金額2を設定します。
     *
     * @param domesticAmount2 国内使用予約域－支払金額2/ボーナス金額2
     */
    public void setDomesticAmount2(Integer domesticAmount2) {
        this.domesticAmount2 = domesticAmount2;
    }

    /**
     * 国内使用予約域－支払金額3/ボーナス金額3を取得します。
     *
     * @return 国内使用予約域－支払金額3/ボーナス金額3
     */
    public Integer getDomesticAmount3() {
        return domesticAmount3;
    }

    /**
     * 国内使用予約域－支払金額3/ボーナス金額3を設定します。
     *
     * @param domesticAmount3 国内使用予約域－支払金額3/ボーナス金額3
     */
    public void setDomesticAmount3(Integer domesticAmount3) {
        this.domesticAmount3 = domesticAmount3;
    }

    /**
     * 国内使用予約域－支払金額4/ボーナス金額4を取得します。
     *
     * @return 国内使用予約域－支払金額4/ボーナス金額4
     */
    public Integer getDomesticAmount4() {
        return domesticAmount4;
    }

    /**
     * 国内使用予約域－支払金額4/ボーナス金額4を設定します。
     *
     * @param domesticAmount4 国内使用予約域－支払金額4/ボーナス金額4
     */
    public void setDomesticAmount4(Integer domesticAmount4) {
        this.domesticAmount4 = domesticAmount4;
    }

    /**
     * 国内使用予約域－支払金額5/ボーナス金額5を取得します。
     *
     * @return 国内使用予約域－支払金額5/ボーナス金額5
     */
    public Integer getDomesticAmount5() {
        return domesticAmount5;
    }

    /**
     * 国内使用予約域－支払金額5/ボーナス金額5を設定します。
     *
     * @param domesticAmount5 国内使用予約域－支払金額5/ボーナス金額5
     */
    public void setDomesticAmount5(Integer domesticAmount5) {
        this.domesticAmount5 = domesticAmount5;
    }

    /**
     * 国内使用予約域－支払金額6/ボーナス金額6を取得します。
     *
     * @return 国内使用予約域－支払金額6/ボーナス金額6
     */
    public Integer getDomesticAmount6() {
        return domesticAmount6;
    }

    /**
     * 国内使用予約域－支払金額6/ボーナス金額6を設定します。
     *
     * @param domesticAmount6 国内使用予約域－支払金額6/ボーナス金額6
     */
    public void setDomesticAmount6(Integer domesticAmount6) {
        this.domesticAmount6 = domesticAmount6;
    }

    /**
     * オフ/オン区分を取得します。
     *
     * @return オフ/オン区分
     */
    public String getOffOnType() {
        return offOnType;
    }

    /**
     * オフ/オン区分を設定します。
     *
     * @param offOnType オフ/オン区分
     */
    public void setOffOnType(String offOnType) {
        this.offOnType = offOnType;
    }

    /**
     * POSエントリーモードを取得します。
     *
     * @return POSエントリーモード
     */
    public String getPosEntryMode() {
        return posEntryMode;
    }

    /**
     * POSエントリーモードを設定します。
     *
     * @param posEntryMode POSエントリーモード
     */
    public void setPosEntryMode(String posEntryMode) {
        this.posEntryMode = posEntryMode;
    }

    /**
     * チップ・コンディションコードを取得します。
     *
     * @return チップ・コンディションコード
     */
    public String getChipConditionCode() {
        return chipConditionCode;
    }

    /**
     * チップ・コンディションコードを設定します。
     *
     * @param chipConditionCode チップ・コンディションコード
     */
    public void setChipConditionCode(String chipConditionCode) {
        this.chipConditionCode = chipConditionCode;
    }

    /**
     * 強制オンラインを取得します。
     *
     * @return 強制オンライン
     */
    public String getForcedOnline() {
        return forcedOnline;
    }

    /**
     * 強制オンラインを設定します。
     *
     * @param forcedOnline 強制オンライン
     */
    public void setForcedOnline(String forcedOnline) {
        this.forcedOnline = forcedOnline;
    }

    /**
     * 強制承認を取得します。
     *
     * @return 強制承認
     */
    public String getForcedApproval() {
        return forcedApproval;
    }

    /**
     * 強制承認を設定します。
     *
     * @param forcedApproval 強制承認
     */
    public void setForcedApproval(String forcedApproval) {
        this.forcedApproval = forcedApproval;
    }

    /**
     * 処理レベルを取得します。
     *
     * @return 処理レベル
     */
    public String getTransactionLevel() {
        return transactionLevel;
    }

    /**
     * 処理レベルを設定します。
     *
     * @param transactionLevel 処理レベル
     */
    public void setTransactionLevel(String transactionLevel) {
        this.transactionLevel = transactionLevel;
    }

    /**
     * ブランド識別を取得します。
     *
     * @return ブランド識別
     */
    public String getBlandIdentification() {
        return blandIdentification;
    }

    /**
     * ブランド識別を設定します。
     *
     * @param blandIdentification ブランド識別
     */
    public void setBlandIdentification(String blandIdentification) {
        this.blandIdentification = blandIdentification;
    }

    /**
     * 決済連動用ユニーク番号を取得します。
     *
     * @return 決済連動用ユニーク番号
     */
    public String getPayLinkUniqueNo() {
        return payLinkUniqueNo;
    }

    /**
     * 決済連動用ユニーク番号を設定します。
     *
     * @param payLinkUniqueNo 決済連動用ユニーク番号
     */
    public void setPayLinkUniqueNo(String payLinkUniqueNo) {
        this.payLinkUniqueNo = payLinkUniqueNo;
    }

    /**
     * POS番号を取得します。
     *
     * @return POS番号
     */
    public String getPosNo() {
        return posNo;
    }

    /**
     * POS番号を設定します。
     *
     * @param posNo POS番号
     */
    public void setPosNo(String posNo) {
        this.posNo = posNo;
    }

    /**
     * POSレシート番号を取得します。
     *
     * @return POSレシート番号
     */
    public String getPosReceiptNo() {
        return posReceiptNo;
    }

    /**
     * POSレシート番号を設定します。
     *
     * @param posReceiptNo POSレシート番号
     */
    public void setPosReceiptNo(String posReceiptNo) {
        this.posReceiptNo = posReceiptNo;
    }

    /**
     * 予備（要求）を取得します。
     *
     * @return 予備（要求）
     */
    public String getReserveRequest() {
        return reserveRequest;
    }

    /**
     * 予備（要求）を設定します。
     *
     * @param reserveRequest 予備（要求）
     */
    public void setReserveRequest(String reserveRequest) {
        this.reserveRequest = reserveRequest;
    }

    /**
     * 業務コードを取得します。
     *
     * @return 業務コード
     */
    public Integer getBizCd() {
        return bizCd;
    }

    /**
     * 業務コードを設定します。
     *
     * @param bizCd 業務コード
     */
    public void setBizCd(Integer bizCd) {
        this.bizCd = bizCd;
    }

    /**
     * 被仕向会社コード（加盟店契約会社コード）を取得します。
     *
     * @return 被仕向会社コード（加盟店契約会社コード）
     */
    public String getDstCoCdMemStoreCoCd() {
        return dstCoCdMemStoreCoCd;
    }

    /**
     * 被仕向会社コード（加盟店契約会社コード）を設定します。
     *
     * @param dstCoCdMemStoreCoCd 被仕向会社コード（加盟店契約会社コード）
     */
    public void setDstCoCdMemStoreCoCd(String dstCoCdMemStoreCoCd) {
        this.dstCoCdMemStoreCoCd = dstCoCdMemStoreCoCd;
    }

    /**
     * プロセシングコードを取得します。
     *
     * @return プロセシングコード
     */
    public String getProcessingCd() {
        return processingCd;
    }

    /**
     * プロセシングコードを設定します。
     *
     * @param processingCd プロセシングコード
     */
    public void setProcessingCd(String processingCd) {
        this.processingCd = processingCd;
    }

    /**
     * 現地取引日時（取引日時）を取得します。
     *
     * @return 現地取引日時（取引日時）
     */
    public Date getLocalDealDateDealDate() {
        if (localDealDateDealDate == null) {
            return null;
        } else {
            return new Date(localDealDateDealDate.getTime());
        }
    }

    /**
     * 現地取引日時（取引日時）を設定します。
     *
     * @param localDealDateDealDate 現地取引日時（取引日時）
     */
    public void setLocalDealDateDealDate(Date localDealDateDealDate) {
        if (localDealDateDealDate == null) {
            this.localDealDateDealDate = null;
        } else {
            this.localDealDateDealDate =
                new Date(localDealDateDealDate.getTime());
        }
    }

    /**
     * 収集日を取得します。
     *
     * @return 収集日
     */
    public String getCollectionDate() {
        return collectionDate;
    }

    /**
     * 収集日を設定します。
     *
     * @param collectionDate 収集日
     */
    public void setCollectionDate(String collectionDate) {
        this.collectionDate = collectionDate;
    }

    /**
     * 商品コードを取得します。
     *
     * @return 商品コード
     */
    public String getItemCd() {
        return itemCd;
    }

    /**
     * 商品コードを設定します。
     *
     * @param itemCd 商品コード
     */
    public void setItemCd(String itemCd) {
        this.itemCd = itemCd;
    }

    /**
     * ファンクションコードを取得します。
     *
     * @return ファンクションコード
     */
    public Integer getFunctionCd() {
        return functionCd;
    }

    /**
     * ファンクションコードを設定します。
     *
     * @param functionCd ファンクションコード
     */
    public void setFunctionCd(Integer functionCd) {
        this.functionCd = functionCd;
    }

    /**
     * 加盟店業種コードを取得します。
     *
     * @return 加盟店業種コード
     */
    public String getMemberStoreCategoryCd() {
        return memberStoreCategoryCd;
    }

    /**
     * 加盟店業種コードを設定します。
     *
     * @param memberStoreCategoryCd 加盟店業種コード
     */
    public void setMemberStoreCategoryCd(String memberStoreCategoryCd) {
        this.memberStoreCategoryCd = memberStoreCategoryCd;
    }

    /**
     * 加盟店会社コードを取得します。
     *
     * @return 加盟店会社コード
     */
    public String getMemberStoreCompanyCd() {
        return memberStoreCompanyCd;
    }

    /**
     * 加盟店会社コードを設定します。
     *
     * @param memberStoreCompanyCd 加盟店会社コード
     */
    public void setMemberStoreCompanyCd(String memberStoreCompanyCd) {
        this.memberStoreCompanyCd = memberStoreCompanyCd;
    }

    /**
     * 加盟店端末番号を取得します。
     *
     * @return 加盟店端末番号
     */
    public String getMemberStoreTerminalNo() {
        return memberStoreTerminalNo;
    }

    /**
     * 加盟店端末番号を設定します。
     *
     * @param memberStoreTerminalNo 加盟店端末番号
     */
    public void setMemberStoreTerminalNo(String memberStoreTerminalNo) {
        this.memberStoreTerminalNo = memberStoreTerminalNo;
    }

    /**
     * 加盟店番号を取得します。
     *
     * @return 加盟店番号
     */
    public String getMemberStoreNo() {
        return memberStoreNo;
    }

    /**
     * 加盟店番号を設定します。
     *
     * @param memberStoreNo 加盟店番号
     */
    public void setMemberStoreNo(String memberStoreNo) {
        this.memberStoreNo = memberStoreNo;
    }

    /**
     * ICカード関連データ長を取得します。
     *
     * @return ICカード関連データ長
     */
    public Integer getIcCreditCardRelatedSize() {
        return icCreditCardRelatedSize;
    }

    /**
     * ICカード関連データ長を設定します。
     *
     * @param icCreditCardRelatedSize ICカード関連データ長
     */
    public void setIcCreditCardRelatedSize(Integer icCreditCardRelatedSize) {
        this.icCreditCardRelatedSize = icCreditCardRelatedSize;
    }

    /**
     * ICカード関連データを取得します。
     *
     * @return ICカード関連データ
     */
    public Byte[] getIcCreditCardRelatedData() {

        if (icCreditCardRelatedData == null) {
            return new Byte[0];
        }
        return icCreditCardRelatedData.clone();
    }

    /**
     * ICカード関連データを設定します。
     *
     * @param icCreditCardRelatedData ICカード関連データ
     */
    public void setIcCreditCardRelatedData(Byte[] icCreditCardRelatedData) {
        if (icCreditCardRelatedData == null) {
            this.icCreditCardRelatedData = null;
        } else {
            this.icCreditCardRelatedData = icCreditCardRelatedData.clone();
        }
    }

    /**
     * オリジナルデータエレメントを取得します。
     *
     * @return オリジナルデータエレメント
     */
    public String getOriginalDataElement() {
        return originalDataElement;
    }

    /**
     * オリジナルデータエレメントを設定します。
     *
     * @param originalDataElement オリジナルデータエレメント
     */
    public void setOriginalDataElement(String originalDataElement) {
        this.originalDataElement = originalDataElement;
    }

    /**
     * 国内使用予約域－端末識別番号を取得します。
     *
     * @return 国内使用予約域－端末識別番号
     */
    public String getDomesticTerminalIdNo() {
        return domesticTerminalIdNo;
    }

    /**
     * 国内使用予約域－端末識別番号を設定します。
     *
     * @param domesticTerminalIdNo 国内使用予約域－端末識別番号
     */
    public void setDomesticTerminalIdNo(String domesticTerminalIdNo) {
        this.domesticTerminalIdNo = domesticTerminalIdNo;
    }

    /**
     * カードネット拡張使用域－取消用元取引銀聯番号（C03）を取得します。
     *
     * @return カードネット拡張使用域－取消用元取引銀聯番号（C03）
     */
    public String getCardnetRevGinrenNo() {
        return cardnetRevGinrenNo;
    }

    /**
     * カードネット拡張使用域－取消用元取引銀聯番号（C03）を設定します。
     *
     * @param cardnetRevGinrenNo カードネット拡張使用域－取消用元取引銀聯番号（C03）
     */
    public void setCardnetRevGinrenNo(String cardnetRevGinrenNo) {
        this.cardnetRevGinrenNo = cardnetRevGinrenNo;
    }

    /**
     * カードネット拡張使用域－取消用元取引銀聯処理日時（C04)を取得します。
     *
     * @return カードネット拡張使用域－取消用元取引銀聯処理日時（C04)
     */
    public String getCardnetRevGinrenProcDate() {
        return cardnetRevGinrenProcDate;
    }

    /**
     * カードネット拡張使用域－取消用元取引銀聯処理日時（C04)を設定します。
     *
     * @param cardnetRevGinrenProcDate カードネット拡張使用域－取消用元取引銀聯処理日時（C04)
     */
    public void setCardnetRevGinrenProcDate(String cardnetRevGinrenProcDate) {
        this.cardnetRevGinrenProcDate = cardnetRevGinrenProcDate;
    }

    /**
     * カードネット拡張使用域－取消用元取引承認番号（C05）を取得します。
     *
     * @return カードネット拡張使用域－取消用元取引承認番号（C05）
     */
    public String getCardnetRevGinrenAuthNo() {
        return cardnetRevGinrenAuthNo;
    }

    /**
     * カードネット拡張使用域－取消用元取引承認番号（C05）を設定します。
     *
     * @param cardnetRevGinrenAuthNo カードネット拡張使用域－取消用元取引承認番号（C05）
     */
    public void setCardnetRevGinrenAuthNo(String cardnetRevGinrenAuthNo) {
        this.cardnetRevGinrenAuthNo = cardnetRevGinrenAuthNo;
    }

    /**
     * レスポンスコードを取得します。
     *
     * @return レスポンスコード
     */
    public String getResponseCd() {
        return responseCd;
    }

    /**
     * レスポンスコードを設定します。
     *
     * @param responseCd レスポンスコード
     */
    public void setResponseCd(String responseCd) {
        this.responseCd = responseCd;
    }

    /**
     * アクションコードを取得します。
     *
     * @return アクションコード
     */
    public Integer getActionCd() {
        return actionCd;
    }

    /**
     * アクションコードを設定します。
     *
     * @param actionCd アクションコード
     */
    public void setActionCd(Integer actionCd) {
        this.actionCd = actionCd;
    }

    /**
     * 取引金額（応答）を取得します。
     *
     * @return 取引金額（応答）
     */
    public Integer getDealAmountResponse() {
        return dealAmountResponse;
    }

    /**
     * 取引金額（応答）を設定します。
     *
     * @param dealAmountResponse 取引金額（応答）
     */
    public void setDealAmountResponse(Integer dealAmountResponse) {
        this.dealAmountResponse = dealAmountResponse;
    }

    /**
     * システムトレースオーディトナンバを取得します。
     *
     * @return システムトレースオーディトナンバ
     */
    public String getSystemsTraceAuditNumber() {
        return systemsTraceAuditNumber;
    }

    /**
     * システムトレースオーディトナンバを設定します。
     *
     * @param systemsTraceAuditNumber システムトレースオーディトナンバ
     */
    public void setSystemsTraceAuditNumber(String systemsTraceAuditNumber) {
        this.systemsTraceAuditNumber = systemsTraceAuditNumber;
    }

    /**
     * 精査日を取得します。
     *
     * @return 精査日
     */
    public String getCheckDay() {
        return checkDay;
    }

    /**
     * 精査日を設定します。
     *
     * @param checkDay 精査日
     */
    public void setCheckDay(String checkDay) {
        this.checkDay = checkDay;
    }

    /**
     * リトリーバルリファレンスナンバを取得します。
     *
     * @return リトリーバルリファレンスナンバ
     */
    public String getRetrievalRefNumber() {
        return retrievalRefNumber;
    }

    /**
     * リトリーバルリファレンスナンバを設定します。
     *
     * @param retrievalRefNumber リトリーバルリファレンスナンバ
     */
    public void setRetrievalRefNumber(String retrievalRefNumber) {
        this.retrievalRefNumber = retrievalRefNumber;
    }

    /**
     * 承認コードを取得します。
     *
     * @return 承認コード
     */
    public String getAuthorizationCd() {
        return authorizationCd;
    }

    /**
     * 承認コードを設定します。
     *
     * @param authorizationCd 承認コード
     */
    public void setAuthorizationCd(String authorizationCd) {
        this.authorizationCd = authorizationCd;
    }

    /**
     * アクションコード（JCN）を取得します。
     *
     * @return アクションコード（JCN）
     */
    public Integer getActionCdJcn() {
        return actionCdJcn;
    }

    /**
     * アクションコード（JCN）を設定します。
     *
     * @param actionCdJcn アクションコード（JCN）
     */
    public void setActionCdJcn(Integer actionCdJcn) {
        this.actionCdJcn = actionCdJcn;
    }

    /**
     * 国内レスポンスコードを取得します。
     *
     * @return 国内レスポンスコード
     */
    public String getDomesticResponseCd() {
        return domesticResponseCd;
    }

    /**
     * 国内レスポンスコードを設定します。
     *
     * @param domesticResponseCd 国内レスポンスコード
     */
    public void setDomesticResponseCd(String domesticResponseCd) {
        this.domesticResponseCd = domesticResponseCd;
    }

    /**
     * オーソリ判定センターIDを取得します。
     *
     * @return オーソリ判定センターID
     */
    public String getAuthoriDecisionCenterId() {
        return authoriDecisionCenterId;
    }

    /**
     * オーソリ判定センターIDを設定します。
     *
     * @param authoriDecisionCenterId オーソリ判定センターID
     */
    public void setAuthoriDecisionCenterId(String authoriDecisionCenterId) {
        this.authoriDecisionCenterId = authoriDecisionCenterId;
    }

    /**
     * 個社使用予約域を取得します。
     *
     * @return 個社使用予約域
     */
    public String getCompanyUseReserveArea() {
        return companyUseReserveArea;
    }

    /**
     * 個社使用予約域を設定します。
     *
     * @param companyUseReserveArea 個社使用予約域
     */
    public void setCompanyUseReserveArea(String companyUseReserveArea) {
        this.companyUseReserveArea = companyUseReserveArea;
    }

    /**
     * 結果コードを取得します。
     *
     * @return 結果コード
     */
    public String getResultCd() {
        return resultCd;
    }

    /**
     * 結果コードを設定します。
     *
     * @param resultCd 結果コード
     */
    public void setResultCd(String resultCd) {
        this.resultCd = resultCd;
    }

    /**
     * レジクーポン企画番号を取得します。
     *
     * @return レジクーポン企画番号
     */
    public String getCouponPromotionNo() {
        return couponPromotionNo;
    }

    /**
     * レジクーポン企画番号を設定します。
     *
     * @param couponPromotionNo レジクーポン企画番号
     */
    public void setCouponPromotionNo(String couponPromotionNo) {
        this.couponPromotionNo = couponPromotionNo;
    }

    /**
     * 予備（応答）を取得します。
     *
     * @return 予備（応答）
     */
    public String getReserveResponse() {
        return reserveResponse;
    }

    /**
     * 予備（応答）を設定します。
     *
     * @param reserveResponse 予備（応答）
     */
    public void setReserveResponse(String reserveResponse) {
        this.reserveResponse = reserveResponse;
    }

    /**
     * 取引結果種別を取得します。
     *
     * @return 取引結果種別
     */
    public boolean isDealResultType() {
        return dealResultType;
    }

    /**
     * 取引結果種別を設定します。
     *
     * @param dealResultType 取引結果種別
     */
    public void setDealResultType(boolean dealResultType) {
        this.dealResultType = dealResultType;
    }

    /**
     * 加盟店名称を取得します。
     *
     * @return 加盟店名称
     */
    public String getMemberStoreName() {
        return memberStoreName;
    }

    /**
     * 加盟店名称を設定します。
     *
     * @param memberStoreName 加盟店名称
     */
    public void setMemberStoreName(String memberStoreName) {
        this.memberStoreName = memberStoreName;
    }

    /**
     * 加盟店名称（カナ）を取得します。
     *
     * @return 加盟店名称（カナ）
     */
    public String getMemberStoreNameKana() {
        return memberStoreNameKana;
    }

    /**
     * 加盟店名称（カナ）を設定します。
     *
     * @param memberStoreNameKana 加盟店名称（カナ）
     */
    public void setMemberStoreNameKana(String memberStoreNameKana) {
        this.memberStoreNameKana = memberStoreNameKana;
    }

    /**
     * 元取引対面取引履歴UIDを取得します。
     *
     * @return 元取引対面取引履歴UID
     */
    public Long getOriginalRealDealHistUid() {
        return originalRealDealHistUid;
    }

    /**
     * 元取引対面取引履歴UIDを設定します。
     *
     * @param originalRealDealHistUid 元取引対面取引履歴UID
     */
    public void setOriginalRealDealHistUid(Long originalRealDealHistUid) {
        this.originalRealDealHistUid = originalRealDealHistUid;
    }

    /**
     * 所属IDを取得します。
     *
     * @return 所属ID
     */
    public String getDptId() {
        return dptId;
    }

    /**
     * 所属IDを設定します。
     *
     * @param dptId 所属ID
     */
    public void setDptId(String dptId) {
        this.dptId = dptId;
    }

    /**
     * 店舗IDを取得します。
     *
     * @return 店舗ID
     */
    public String getStoreId() {
        return storeId;
    }

    /**
     * 店舗IDを設定します。
     *
     * @param storeId 店舗ID
     */
    public void setStoreId(String storeId) {
        this.storeId = storeId;
    }

    /**
     * 端末IDを取得します。
     *
     * @return 端末ID
     */
    public String getTerminalId() {
        return terminalId;
    }

    /**
     * 端末IDを設定します。
     *
     * @param terminalId 端末ID
     */
    public void setTerminalId(String terminalId) {
        this.terminalId = terminalId;
    }

    /**
     * 端末処理通番を取得します。
     *
     * @return 端末処理通番
     */
    public String getTerminalSerialNo() {
        return terminalSerialNo;
    }

    /**
     * 端末処理通番を設定します。
     *
     * @param terminalSerialNo 端末処理通番
     */
    public void setTerminalSerialNo(String terminalSerialNo) {
        this.terminalSerialNo = terminalSerialNo;
    }

    /**
     * カード番号（暗号化）を取得します。
     *
     * @return カード番号（暗号化）
     */
    public String getCardNoEncryption() {
        return cardNoEncryption;
    }

    /**
     * カード番号（暗号化）を設定します。
     *
     * @param cardNoEncryption カード番号（暗号化）
     */
    public void setCardNoEncryption(String cardNoEncryption) {
        this.cardNoEncryption = cardNoEncryption;
    }

    /**
     * カード番号（マスク）を取得します。
     *
     * @return カード番号（マスク）
     */
    public String getCardNoMask() {
        return cardNoMask;
    }

    /**
     * カード番号（マスク）を設定します。
     *
     * @param cardNoMask カード番号（マスク）
     */
    public void setCardNoMask(String cardNoMask) {
        this.cardNoMask = cardNoMask;
    }

    /**
     * カード番号（下4桁）を取得します。
     *
     * @return カード番号（下4桁）
     */
    public String getCardNoLast4digits() {
        return cardNoLast4digits;
    }

    /**
     * カード番号（下4桁）を設定します。
     *
     * @param cardNoLast4digits カード番号（下4桁）
     */
    public void setCardNoLast4digits(String cardNoLast4digits) {
        this.cardNoLast4digits = cardNoLast4digits;
    }

    /**
     * 提携カードフラグを取得します。
     *
     * @return 提携カードフラグ
     */
    public Boolean isAffiliatedCardFlg() {
        return affiliatedCardFlg;
    }

    /**
     * 提携カードフラグを設定します。
     *
     * @param affiliatedCardFlg 提携カードフラグ
     */
    public void setAffiliatedCardFlg(Boolean affiliatedCardFlg) {
        this.affiliatedCardFlg = affiliatedCardFlg;
    }

    /**
     * 管理画面表示フラグを取得します。
     *
     * @return 管理画面表示フラグ
     */
    public Boolean isOperationDisplayFlg() {
        return operationDisplayFlg;
    }

    /**
     * 管理画面表示フラグを設定します。
     *
     * @param operationDisplayFlg 管理画面表示フラグ
     */
    public void setOperationDisplayFlg(Boolean operationDisplayFlg) {
        this.operationDisplayFlg = operationDisplayFlg;
    }

    /**
     * 未伝送フラグを取得します。
     *
     * @return 未伝送フラグ
     */
    public Boolean isUntransmittedFlg() {
        return untransmittedFlg;
    }

    /**
     * 未伝送フラグを設定します。
     *
     * @param untransmittedFlg 未伝送フラグ
     */
    public void setUntransmittedFlg(Boolean untransmittedFlg) {
        this.untransmittedFlg = untransmittedFlg;
    }

    /**
     * 端末出力データを取得します。
     *
     * @return 端末出力データ
     */
    public Byte[] getTerminalOutputData() {

        if (terminalOutputData == null) {
            return new Byte[0];
        }
        return terminalOutputData.clone();
    }

    /**
     * 端末出力データを設定します。
     *
     * @param terminalOutputData 端末出力データ
     */
    public void setTerminalOutputData(Byte[] terminalOutputData) {
        if (terminalOutputData == null) {
            this.terminalOutputData = null;
        } else {
            this.terminalOutputData = terminalOutputData.clone();
        }
    }

    /**
     * レジクーポン発行フラグを取得します。
     *
     * @return レジクーポン発行フラグ
     */
    public Boolean isCouponReportFlg() {
        return couponReportFlg;
    }

    /**
     * レジクーポン発行フラグを設定します。
     *
     * @param couponReportFlg レジクーポン発行フラグ
     */
    public void setCouponReportFlg(Boolean couponReportFlg) {
        this.couponReportFlg = couponReportFlg;
    }

    /**
     * レジクーポン企画番号1を取得します。
     *
     * @return レジクーポン企画番号1
     */
    public String getCouponPromotionNo1() {
        return couponPromotionNo1;
    }

    /**
     * レジクーポン企画番号1を設定します。
     *
     * @param couponPromotionNo1 レジクーポン企画番号1
     */
    public void setCouponPromotionNo1(String couponPromotionNo1) {
        this.couponPromotionNo1 = couponPromotionNo1;
    }

    /**
     * レジクーポン企画番号2を取得します。
     *
     * @return レジクーポン企画番号2
     */
    public String getCouponPromotionNo2() {
        return couponPromotionNo2;
    }

    /**
     * レジクーポン企画番号2を設定します。
     *
     * @param couponPromotionNo2 レジクーポン企画番号2
     */
    public void setCouponPromotionNo2(String couponPromotionNo2) {
        this.couponPromotionNo2 = couponPromotionNo2;
    }

    /**
     * レジクーポン企画番号3を取得します。
     *
     * @return レジクーポン企画番号3
     */
    public String getCouponPromotionNo3() {
        return couponPromotionNo3;
    }

    /**
     * レジクーポン企画番号3を設定します。
     *
     * @param couponPromotionNo3 レジクーポン企画番号3
     */
    public void setCouponPromotionNo3(String couponPromotionNo3) {
        this.couponPromotionNo3 = couponPromotionNo3;
    }

    /**
     * レジクーポン企画番号4を取得します。
     *
     * @return レジクーポン企画番号4
     */
    public String getCouponPromotionNo4() {
        return couponPromotionNo4;
    }

    /**
     * レジクーポン企画番号4を設定します。
     *
     * @param couponPromotionNo4 レジクーポン企画番号4
     */
    public void setCouponPromotionNo4(String couponPromotionNo4) {
        this.couponPromotionNo4 = couponPromotionNo4;
    }

    /**
     * レジクーポン企画番号5を取得します。
     *
     * @return レジクーポン企画番号5
     */
    public String getCouponPromotionNo5() {
        return couponPromotionNo5;
    }

    /**
     * レジクーポン企画番号5を設定します。
     *
     * @param couponPromotionNo5 レジクーポン企画番号5
     */
    public void setCouponPromotionNo5(String couponPromotionNo5) {
        this.couponPromotionNo5 = couponPromotionNo5;
    }

    /**
     * レジクーポン企画番号6を取得します。
     *
     * @return レジクーポン企画番号6
     */
    public String getCouponPromotionNo6() {
        return couponPromotionNo6;
    }

    /**
     * レジクーポン企画番号6を設定します。
     *
     * @param couponPromotionNo6 レジクーポン企画番号6
     */
    public void setCouponPromotionNo6(String couponPromotionNo6) {
        this.couponPromotionNo6 = couponPromotionNo6;
    }

    /**
     * レジクーポン企画番号7を取得します。
     *
     * @return レジクーポン企画番号7
     */
    public String getCouponPromotionNo7() {
        return couponPromotionNo7;
    }

    /**
     * レジクーポン企画番号7を設定します。
     *
     * @param couponPromotionNo7 レジクーポン企画番号7
     */
    public void setCouponPromotionNo7(String couponPromotionNo7) {
        this.couponPromotionNo7 = couponPromotionNo7;
    }

    /**
     * レジクーポン企画番号8を取得します。
     *
     * @return レジクーポン企画番号8
     */
    public String getCouponPromotionNo8() {
        return couponPromotionNo8;
    }

    /**
     * レジクーポン企画番号8を設定します。
     *
     * @param couponPromotionNo8 レジクーポン企画番号8
     */
    public void setCouponPromotionNo8(String couponPromotionNo8) {
        this.couponPromotionNo8 = couponPromotionNo8;
    }

    /**
     * レジクーポン企画番号9を取得します。
     *
     * @return レジクーポン企画番号9
     */
    public String getCouponPromotionNo9() {
        return couponPromotionNo9;
    }

    /**
     * レジクーポン企画番号9を設定します。
     *
     * @param couponPromotionNo9 レジクーポン企画番号9
     */
    public void setCouponPromotionNo9(String couponPromotionNo9) {
        this.couponPromotionNo9 = couponPromotionNo9;
    }

    /**
     * レジクーポン企画番号10を取得します。
     *
     * @return レジクーポン企画番号10
     */
    public String getCouponPromotionNo10() {
        return couponPromotionNo10;
    }

    /**
     * レジクーポン企画番号10を設定します。
     *
     * @param couponPromotionNo10 レジクーポン企画番号10
     */
    public void setCouponPromotionNo10(String couponPromotionNo10) {
        this.couponPromotionNo10 = couponPromotionNo10;
    }

    /**
     * 所属選択肢名1.を取得します。
     * @return 所属選択肢名1.
     */
    public String getDptSelectItemName1() {
        return dptSelectItemName1;
    }

    /**
     * 所属選択肢名1.を設定します。
     * @param dptSelectItemName1 所属選択肢名1.
     */
    public void setDptSelectItemName1(String dptSelectItemName1) {
        this.dptSelectItemName1 = dptSelectItemName1;
    }

    /**
     * 所属選択肢名2.を取得します。
     * @return 所属選択肢名2.
     */
    public String getDptSelectItemName2() {
        return dptSelectItemName2;
    }

    /**
     * 所属選択肢名2.を設定します。
     * @param dptSelectItemName2 所属選択肢名2.
     */
    public void setDptSelectItemName2(String dptSelectItemName2) {
        this.dptSelectItemName2 = dptSelectItemName2;
    }

    /**
     * 店舗選択肢名1.を取得します。
     * @return 店舗選択肢名1.
     */
    public String getStoreSelectItemName1() {
        return storeSelectItemName1;
    }

    /**
     * 店舗選択肢名1.を設定します。
     * @param storeSelectItemName1 店舗選択肢名1.
     */
    public void setStoreSelectItemName1(String storeSelectItemName1) {
        this.storeSelectItemName1 = storeSelectItemName1;
    }

    /**
     * 店舗選択肢名2.を取得します。
     * @return 店舗選択肢名2.
     */
    public String getStoreSelectItemName2() {
        return storeSelectItemName2;
    }

    /**
     * 店舗選択肢名2.を設定します。
     * @param storeSelectItemName2 店舗選択肢名2.
     */
    public void setStoreSelectItemName2(String storeSelectItemName2) {
        this.storeSelectItemName2 = storeSelectItemName2;
    }

    /**
     * 端末選択肢名1.を取得します。
     * @return 端末選択肢名1.
     */
    public String getTerminalSelectItemName1() {
        return terminalSelectItemName1;
    }

    /**
     * 端末選択肢名1.を設定します。
     * @param terminalSelectItemName1 端末選択肢名1.
     */
    public void setTerminalSelectItemName1(String terminalSelectItemName1) {
        this.terminalSelectItemName1 = terminalSelectItemName1;
    }

    /**
     * 端末選択肢名2.を取得します。
     * @return 端末選択肢名2.
     */
    public String getTerminalSelectItemName2() {
        return terminalSelectItemName2;
    }

    /**
     * 端末選択肢名2.を設定します。
     * @param terminalSelectItemName2 端末選択肢名2.
     */
    public void setTerminalSelectItemName2(String terminalSelectItemName2) {
        this.terminalSelectItemName2 = terminalSelectItemName2;
    }

    /**
     * 要求取消フラグを取得します。
     * @return 要求取消フラグ
     */
    public Boolean getRrevokeFlg() {
        return revokeFlg;
    }

    /**
     * 要求取消フラグを設定します。
     * @param revokeFlg 要求取消フラグ
     */
    public void setRevokeFlg(Boolean revokeFlg) {
        this.revokeFlg = revokeFlg;
    }

    /**
     * IC対応端末区分を取得します。
     * @return IC対応端末区分
     */
    public String getIcTerminalType() {
        return icTerminalType;
    }

    /**
     * IC対応端末区分を設定します。
     * @param icTerminalType IC対応端末区分
     */
    public void setIcTerminalType(String icTerminalType) {
        this.icTerminalType = icTerminalType;
    }

    /**
     * CAPS送信済フラグを取得します。
     * @return CAPS送信済フラグ
     */
    public Boolean getCapsSentFlg() {
        return capsSentFlg;
    }

    /**
     * CAPS送信済フラグを設定します。
     * @param capsSentFlg CAPS送信済フラグ
     */
    public void setCapsSentFlg(Boolean capsSentFlg) {
        this.capsSentFlg = capsSentFlg;
    }

    /**
     * 決済手段UIDを取得します。
     *
     * @return 決済手段UID
     */
    public Integer getPaymentWayUid() {
        return paymentWayUid;
    }

    /**
     * 決済手段UIDを設定します。
     *
     * @param paymentWayUid 決済手段UID
     */
    public void setPaymentWayUid(Integer paymentWayUid) {
        this.paymentWayUid = paymentWayUid;
    }

    /**
     * 決済種別UIDを取得します。
     *
     * @return 決済種別UID
     */
    public Integer getPaymentTypeUid() {
        return paymentTypeUid;
    }

    /**
     * 決済種別UIDを設定します。
     *
     * @param paymentTypeUid 決済種別UID
     */
    public void setPaymentTypeUid(Integer paymentTypeUid) {
        this.paymentTypeUid = paymentTypeUid;
    }

    /**
     * 取引結果状態UIDを取得します。
     *
     * @return 取引結果状態UID
     */
    public Integer getDealResultStatusUid() {
        return dealResultStatusUid;
    }

    /**
     * 取引結果状態UIDを設定します。
     *
     * @param dealResultStatusUid 取引結果状態UID
     */
    public void setDealResultStatusUid(Integer dealResultStatusUid) {
        this.dealResultStatusUid = dealResultStatusUid;
    }

    /**
     * 売上ファイル状態UIDを取得します。
     *
     * @return 売上ファイル状態UID
     */
    public Integer getCapFileStatusUid() {
        return capFileStatusUid;
    }

    /**
     * 売上ファイル状態UIDを設定します。
     *
     * @param capFileStatusUid 売上ファイル状態UID
     */
    public void setCapFileStatusUid(Integer capFileStatusUid) {
        this.capFileStatusUid = capFileStatusUid;
    }

    /**
     * 売上ファイル送信状態UIDを取得します。
     *
     * @return 売上ファイル送信状態UID
     */
    public Integer getCapFileExportStatusUid() {
        return capFileExportStatusUid;
    }

    /**
     * 売上ファイル送信状態UIDを設定します。
     *
     * @param capFileExportStatusUid 売上ファイル送信状態UID
     */
    public void setCapFileExportStatusUid(Integer capFileExportStatusUid) {
        this.capFileExportStatusUid = capFileExportStatusUid;
    }

    /**
     * 支払区分UIDを取得します。
     *
     * @return 支払区分UID
     */
    public Integer getCreditPaymentTypeUid() {
        return creditPaymentTypeUid;
    }

    /**
     * 支払区分UIDを設定します。
     *
     * @param creditPaymentTypeUid 支払区分UID
     */
    public void setCreditPaymentTypeUid(Integer creditPaymentTypeUid) {
        this.creditPaymentTypeUid = creditPaymentTypeUid;
    }

    /**
     * 対面取引状態UIDを取得します。
     *
     * @return 対面取引状態UID
     */
    public Integer getRealDealStatusUid() {
        return realDealStatusUid;
    }

    /**
     * 対面取引状態UIDを設定します。
     *
     * @param realDealStatusUid 対面取引状態UID
     */
    public void setRealDealStatusUid(Integer realDealStatusUid) {
        this.realDealStatusUid = realDealStatusUid;
    }

    /**
     * 取引種別UIDを取得します。
     *
     * @return 取引種別UID
     */
    public Integer getDealTypeUid() {
        return dealTypeUid;
    }

    /**
     * 取引種別UIDを設定します。
     *
     * @param dealTypeUid 取引種別UID
     */
    public void setDealTypeUid(Integer dealTypeUid) {
        this.dealTypeUid = dealTypeUid;
    }

    /**
     * 操作種別UIDを取得します。
     *
     * @return 操作種別UID
     */
    public Integer getOperateTypeUid() {
        return operateTypeUid;
    }

    /**
     * 操作種別UIDを設定します。
     *
     * @param operateTypeUid 操作種別UID
     */
    public void setOperateTypeUid(Integer operateTypeUid) {
        this.operateTypeUid = operateTypeUid;
    }

    /**
     * カード会社UIDを取得します。
     *
     * @return カード会社UID
     */
    public CreditCardCoEntity getCreditCardCoEntity() {
        return creditCardCoEntity;
    }

    /**
     * カード会社UIDを設定します。
     *
     * @param creditCardCoEntity カード会社UID
     */
    public void setCreditCardCoEntity(CreditCardCoEntity creditCardCoEntity) {
        this.creditCardCoEntity = creditCardCoEntity;
    }

    /**
     * 提携カードUIDを取得します。
     *
     * @return 提携カードUID
     */
    public AffiliatedCardEntity getAffiliatedCardEntity() {
        return affiliatedCardEntity;
    }

    /**
     * 提携カードUIDを設定します。
     *
     * @param affiliatedCardEntity 提携カードUID
     */
    public void setAffiliatedCardEntity(AffiliatedCardEntity affiliatedCardEntity) {
        this.affiliatedCardEntity = affiliatedCardEntity;
    }

    /**
     * 端末UIDを取得します。
     *
     * @return 端末UID
     */
    public TerminalEntity getTerminalEntity() {
        return terminalEntity;
    }

    /**
     * 端末UIDを設定します。
     *
     * @param terminalEntity 端末UID
     */
    public void setTerminalEntity(TerminalEntity terminalEntity) {
        this.terminalEntity = terminalEntity;
    }

    /**
     * 対面取引UIDを取得します。
     *
     * @return 対面取引UID
     */
    public Long getRealDealUid() {
        return realDealUid;
    }

    /**
     * 対面取引UIDを設定します。
     *
     * @param realDealUid 対面取引UID
     */
    public void setRealDealUid(Long realDealUid) {
        this.realDealUid = realDealUid;
    }

    /**
     * （SYS）登録日時を取得します。
     *
     * @return （SYS）登録日時
     */
    public Date getRegisteredDate() {
        if (registeredDate == null) {
            return null;
        } else {
            return new Date(registeredDate.getTime());
        }
    }

    /**
     * （SYS）登録日時を設定します。
     *
     * @param registeredDate （SYS）登録日時
     */
    public void setRegisteredDate(Date registeredDate) {
        if (registeredDate == null) {
            this.registeredDate = null;
        } else {
            this.registeredDate = new Date(registeredDate.getTime());
        }
    }

    /**
     * （SYS）登録ユーザUIDを取得します。
     *
     * @return （SYS）登録ユーザUID
     */
    public UserEntity getRegisterUserEntity() {
        return registerUserEntity;
    }

    /**
     * （SYS）登録ユーザUIDを設定します。
     *
     * @param registerUserEntity （SYS）登録ユーザUID
     */
    public void setRegisterUserEntity(UserEntity registerUserEntity) {
        this.registerUserEntity = registerUserEntity;
    }

    /**
     * （SYS）更新日時を取得します。
     * @return （SYS）更新日時
     */
    public Date getModifiedDate() {
        if (modifiedDate == null) {
            return null;
        } else {
            return new Date(modifiedDate.getTime());
        }
    }

    /**
     * （SYS）更新日時を設定します。
     *
     * @param modifiedDate （SYS）更新日時
     */
    public void setModifiedDate(Date modifiedDate) {
        if (modifiedDate == null) {
            this.modifiedDate = null;
        } else {
            this.modifiedDate = new Date(modifiedDate.getTime());
        }
    }

    /**
     * （SYS）更新ユーザUIDを取得します。
     * @return （SYS）更新ユーザUID
     */
    public UserEntity getModifyUserEntity() {
        return modifyUserEntity;
    }

    /**
     * （SYS）更新ユーザUIDを設定します。
     *
     * @param modifyUserEntity （SYS）更新ユーザUID
     */
    public void setModifyUserEntity(UserEntity modifyUserEntity) {
        this.modifyUserEntity = modifyUserEntity;
    }

}

package jp.co.dnp.pssgw.payment.core.db.entity.tenant;

import java.util.Date;
import javax.persistence.Access;
import javax.persistence.AccessType;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.FetchType;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.JoinColumn;
import javax.persistence.ManyToOne;
import javax.persistence.OneToOne;
import javax.persistence.SequenceGenerator;
import javax.persistence.Table;
import javax.persistence.Temporal;
import javax.persistence.TemporalType;

import jp.co.dnp.pssgw.payment.core.db.entity.BaseEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.UserEntity;

/**
 * <p>対面取引 エンティティ。</p>
 */
@Entity
@Table(name = "REAL_DEAL_TBL")
@Access(AccessType.FIELD)
public class RealDealEntity extends BaseEntity {

    /** 対面取引UID. */
    @Id
    @Column(name = "REAL_DEAL_UID")
    @GeneratedValue(
        strategy = GenerationType.AUTO,
        generator = "SEQ_REAL_DEAL_UID")
    @SequenceGenerator(
        name = "SEQ_REAL_DEAL_UID",
        sequenceName = "COMMON.SEQ_REAL_DEAL_UID",
        allocationSize = 1)
    private long realDealUid;

    /** ロックフラグ. */
    @Column(name = "LOCK_FLG")
    private boolean lock;

    /** 最終操作_対面取引履歴UID. */
    @OneToOne(
        fetch = FetchType.LAZY,
        cascade = { },
        orphanRemoval = false)
    @JoinColumn(name = "LAST_OPE_REAL_DEAL_HIS_UID")
    private RealDealHistoryEntity lastOperationRealDealHistoryEntity;

    /** 最終成功操作_対面取引履歴UID. */
    @OneToOne(
        fetch = FetchType.LAZY,
        cascade = { },
        orphanRemoval = false)
    @JoinColumn(name = "LAST_SUC_OPE_REAL_DEAL_HIS_UID")
    private RealDealHistoryEntity lastSuccessOperationRealDealHistoryEntity;

    /** 最終成功アドバイス_対面取引履歴UID. */
    @OneToOne(
        fetch = FetchType.LAZY,
        cascade = { },
        orphanRemoval = false)
    @JoinColumn(name = "LAST_SUC_ADV_REAL_DEAL_HIS_UID")
    private RealDealHistoryEntity lastSuccessAdviceRealDealHistoryEntity;

    /** 登録日時. */
    @Column(name = "REGISTERED_DATE")
    @Temporal(TemporalType.TIMESTAMP)
    private Date registeredDate;

    /** 登録ユーザ. */
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "REGISTER_USER_UID")
    private UserEntity registerUserEntity;

    /** 更新日時. */
    @Column(name = "MODIFIED_DATE")
    @Temporal(TemporalType.TIMESTAMP)
    private Date modifiedDate;

    /** 更新ユーザ. */
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "MODIFY_USER_UID")
    private UserEntity modifyUserEntity;

    /**
     * <p>Hibernate 用引数なしコンストラクタ。</p>
     *
     */
    public RealDealEntity() {
        // Hibernate 用引数なしコンストラクタ
    }

    /**
     * 対面取引UID.を取得します。
     * @return 対面取引UID.
     */
    public long getRealDealUid() {
        return realDealUid;
    }

    /**
     * 対面取引UID.を設定します。
     * @param realDealUid 対面取引UID.
     */
    public void setRealDealUid(long realDealUid) {
        this.realDealUid = realDealUid;
    }

    /**
     * ロックフラグ.を取得します。
     * @return ロックフラグ.
     */
    public boolean isLock() {
        return lock;
    }

    /**
     * ロックフラグ.を設定します。
     * @param lock ロックフラグ.
     */
    public void setLock(boolean lock) {
        this.lock = lock;
    }

    /**
     * 最終操作_対面取引履歴UID.を取得します。
     * @return 最終操作_対面取引履歴UID.
     */
    public RealDealHistoryEntity getLastOperationRealDealHistoryEntity() {
        return lastOperationRealDealHistoryEntity;
    }

    /**
     * 最終操作_対面取引履歴UID.を設定します。
     * @param lastOperationRealDealHistoryEntity 最終操作_対面取引履歴UID.
     */
    public void setLastOperationRealDealHistoryEntity(RealDealHistoryEntity lastOperationRealDealHistoryEntity) {
        this.lastOperationRealDealHistoryEntity = lastOperationRealDealHistoryEntity;
    }

    /**
     * 最終成功操作_対面取引履歴UID.を取得します。
     * @return 最終成功操作_対面取引履歴UID.
     */
    public RealDealHistoryEntity getLastSuccessOperationRealDealHistoryEntity() {
        return lastSuccessOperationRealDealHistoryEntity;
    }

    /**
     * 最終成功操作_対面取引履歴UID.を設定します。
     * @param lastSuccessOperationRealDealHistoryEntity 最終成功操作_対面取引履歴UID.
     */
    public void setLastSuccessOperationRealDealHistoryEntity(
        RealDealHistoryEntity lastSuccessOperationRealDealHistoryEntity) {
        this.lastSuccessOperationRealDealHistoryEntity = lastSuccessOperationRealDealHistoryEntity;
    }

    /**
     * 最終成功アドバイス_対面取引履歴UID.を取得します。
     * @return 最終成功アドバイス_対面取引履歴UID.
     */
    public RealDealHistoryEntity getLastSuccessAdviceRealDealHistoryEntity() {
        return lastSuccessAdviceRealDealHistoryEntity;
    }

    /**
     * 最終成功アドバイス_対面取引履歴UID.を設定します。
     * @param lastSuccessAdviceRealDealHistoryEntity 最終成功アドバイス_対面取引履歴UID.
     */
    public void setLastSuccessAdviceRealDealHistoryEntity(
        RealDealHistoryEntity lastSuccessAdviceRealDealHistoryEntity) {
        this.lastSuccessAdviceRealDealHistoryEntity = lastSuccessAdviceRealDealHistoryEntity;
    }

    /**
     * 登録日時.を取得します。
     * @return 登録日時.
     */
    public Date getRegisteredDate() {
        if (registeredDate == null) {
            return null;
        } else {
            return new Date(registeredDate.getTime());
        }
    }

    /**
     * 登録日時.を設定します。
     * @param registeredDate 登録日時.
     */
    public void setRegisteredDate(Date registeredDate) {
        if (registeredDate == null) {
            this.registeredDate = null;
        } else {
            this.registeredDate = new Date(registeredDate.getTime());
        }
    }

    /**
     * 登録ユーザ.を取得します。
     * @return 登録ユーザ.
     */
    public UserEntity getRegisterUserEntity() {
        return registerUserEntity;
    }

    /**
     * 登録ユーザ.を設定します。
     * @param registerUserEntity 登録ユーザ.
     */
    public void setRegisterUserEntity(UserEntity registerUserEntity) {
        this.registerUserEntity = registerUserEntity;
    }

    /**
     * 更新日時.を取得します。
     * @return 更新日時.
     */
    public Date getModifiedDate() {
        if (modifiedDate == null) {
            return null;
        } else {
            return new Date(modifiedDate.getTime());
        }
    }

    /**
     * 更新日時.を設定します。
     * @param modifiedDate 更新日時.
     */
    public void setModifiedDate(Date modifiedDate) {
        if (modifiedDate == null) {
            this.modifiedDate = null;
        } else {
            this.modifiedDate = new Date(modifiedDate.getTime());
        }
    }

    /**
     * 更新ユーザ.を取得します。
     * @return 更新ユーザ.
     */
    public UserEntity getModifyUserEntity() {
        return modifyUserEntity;
    }

    /**
     * 更新ユーザ.を設定します。
     * @param modifyUserEntity 更新ユーザ.
     */
    public void setModifyUserEntity(UserEntity modifyUserEntity) {
        this.modifyUserEntity = modifyUserEntity;
    }

}
