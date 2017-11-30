package jp.co.dnp.pssgw.payment.gw.service.paylogic.credit2;

import java.util.Date;
import java.util.List;
import java.util.Map;

import jp.co.dnp.pssgw.payment.core.ApplicationResource;
import jp.co.dnp.pssgw.payment.core.AssertionException;
import jp.co.dnp.pssgw.payment.core.FatalException;
import jp.co.dnp.pssgw.payment.core.db.dao.common.CreditTerminalDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.TerminalDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.RealDealDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.RealDealHistoryDao;
import jp.co.dnp.pssgw.payment.core.db.entity.common.AffiliatedCardEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.ClientCompanyEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditCardCoEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.DepartmentEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.StoreEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.TerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.CommonRequestHistoryEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.RealDealEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.RealDealHistoryEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.hibernate.SequenceAccessorUtils;
import jp.co.dnp.pssgw.payment.core.setting.ApplicationConfig;
import jp.co.dnp.pssgw.payment.core.setting.ApplicationProperty;
import jp.co.dnp.pssgw.payment.core.util.CardNoUtility;
import jp.co.dnp.pssgw.payment.core.util.DBUtility;
import jp.co.dnp.pssgw.payment.core.util.DateUtility;
import jp.co.dnp.pssgw.payment.core.util.encrypt.DecryptUtility;
import jp.co.dnp.pssgw.payment.core.util.encrypt.EncryptUtility;
import jp.co.dnp.pssgw.payment.core.util.formatter.StringFormatter;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentConst;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentValidators;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CapFileExportStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CapFileStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CardMedia;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CreditPaymentType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.DealResultStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.DealResultType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.DealType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.OperateType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.OperationDisplayFlg;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentWay;
import jp.co.dnp.pssgw.payment.gw.constants.enums.RealDealStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.Sequence;
import jp.co.dnp.pssgw.payment.gw.logger.PaymentLogger;
import jp.co.dnp.pssgw.payment.gw.plugins.coupon.CashRegisterCoupon;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.PaymentLogic;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.CapsClient;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.exception.CapsClientException;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.exception.CapsClientParameterException;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.exception.CapsClientTimeoutException;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsLog;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestAuthory;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestAuthoryAdvice;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestBase;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestGathering;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsResponseAuthory;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsResponseAuthoryAdvice;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsResponseBase;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsResponseGathering;
import jp.co.dnp.pssgw.payment.gw.service.util.concurrent.ExecuteController;
import jp.co.dnp.pssgw.payment.gw.service.util.concurrent.Ticket;

import org.apache.commons.codec.DecoderException;
import org.apache.commons.lang.ArrayUtils;
import org.apache.commons.lang3.StringUtils;
import org.hibernate.HibernateException;
import org.hibernate.exception.ConstraintViolationException;

/**
 * 対面クレジットロジッククラス。
 *
 * @author d317450
 */
public abstract class PaymentLogicRealCredit extends PaymentLogic {

    /** ロガー。 */
    private PaymentLogger logger =
        PaymentLogger.getLogger(PaymentLogicRealCredit.class);

    /** クレジット端末。 */
    private CreditTerminalEntity creditTerminalEntity = null;

    /** 端末。 */
    private TerminalEntity terminalEntity = null;

    /** 店舗。 */
    private StoreEntity storeEntity = null;

    /** 所属。 */
    private DepartmentEntity departmentEntity = null;

    /** 契約企業。 */
    private ClientCompanyEntity clientCompanyEntity = null;

    /** 所属選択肢名1。 */
    private String dptSelectItemName1 = null;

    /** 所属選択肢名2。 */
    private String dptSelectItemName2 = null;

    /** 店舗選択肢名1。 */
    private String storeSelectItemName1 = null;

    /** 店舗選択肢名2。 */
    private String storeSelectItemName2 = null;

    /** 端末選択肢名1。 */
    private String terminalSelectItemName1 = null;

    /** 端末選択肢名2。 */
    private String terminalSelectItemName2 = null;

    /** 通信ID。 */
    private long commId = 0;

    /** 共通リクエスト通信履歴。 */
    private CommonRequestHistoryEntity commonRequestHistoryEntity = null;

    /** 対面取引履歴。 */
    private RealDealHistoryEntity realDealHistoryEntity = null;

    /** 対面取引。 */
    private RealDealEntity realDealEntity = null;

    /** 元対面取引履歴。 */
    private RealDealHistoryEntity originalRealDealHistoryEntity = null;

    /** 元々対面取引履歴。 */
    private RealDealHistoryEntity cancelOriginalRealDealHistoryEntity = null;

    /** オーソリアドバイスの対面取引履歴。 */
    private RealDealHistoryEntity authoryAdviceRealDealHistoryEntity = null;

    /** 復号化。 */
    private DecryptUtility decryptUtility;

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @author d317450
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicRealCredit(DatabaseSession databaseSession) {
        super(databaseSession);
    }

    /**
     * <p>
     * 対面クレジット決済共通ロジック。
     * </p>
     *
     * @author d317450
     *
     * @param paymentRequest 決済共通リクエスト
     * @return 決済共通レスポンス
     * @throws PaymentException 決済サービス例外
     */
    @Override
    public PaymentResponse execute(PaymentRequest paymentRequest) throws PaymentException {

        PaymentResponse paymentResponse = new PaymentResponse();

        try {
            logger.info(START_LOGIC_MESSAGE + getClass().getSimpleName());

            // 決済共通レスポンス情報（必須項目）の設定
            initPaymentResponse(paymentRequest, paymentResponse);

            // リクエスト情報の入力チェック
            logger.info("決済共通リクエスト情報の入力チェック");
            String errorCode = validateParam(paymentRequest);
            if (!PaymentErrorCode.isSuccess(errorCode)) {
                logger.log(errorCode);

                paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
                    errorCode);
                return paymentResponse;
            }

            // 端末情報の有効性チェック
            checkTerminalInfo(paymentRequest);

            // 決済共通レスポンス情報（商品コード）の設定（返品、承認後売上）
            setPaymentResponseCmdCode(paymentRequest, paymentResponse);

            // 属性情報の問合せ
            inquiryAttributeInfo(getTerminalEntity().getTerminalUid());

            // テナントデータベースのセッション取得
            logger.info("テナントデータベースのセッション取得: clientCompanyUid=" + clientCompanyEntity.getClientCompanyUid());
            setClientCompanyUid(clientCompanyEntity.getClientCompanyUid());
            getTenantSession();

            // 通信ID取得
            commId = PaymentLogicCreditCommons.generateCommId(getTenantSession());
            logger.info("commId=" + commId);

            // 通信履歴の出力（端末-GW間[要求]）
            logger.info("通信履歴の出力（端末-GW間[要求]）: commId=" + commId);
            commonRequestHistoryEntity =
                PaymentLogicCreditCommons.insertRequestHistoryReal(paymentRequest,
                    getCommId(),
                    getClientCompanyUid(),
                    getDptSelectItemName1(),
                    getDptSelectItemName2(),
                    getStoreSelectItemName1(),
                    getStoreSelectItemName2(),
                    getTerminalSelectItemName1(),
                    getTerminalSelectItemName2(),
                    getClientCompanyEntity().isPaymentLinkUseFlg(),
                    getTerminalEntity(),
                    getStoreEntity(),
                    getDepartmentEntity(),
                    getClientCompanyUser(),
                    getTenantSession());
            setCommonRequestHistoryEntity(commonRequestHistoryEntity);

            try {
                // ロジックコア実行
                executeLogic(paymentRequest, paymentResponse);
            } catch (HibernateException e) {
                logger.log(getDbErrorCd(), e);
                paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
                    getDbErrorCd());
            } catch (PaymentException e) {
                logger.log(e);
                paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
                    e.getErrorCode());
            } finally {

                // 通信履歴の出力（端末-GW間[応答]）
                logger.info("通信履歴の出力（端末-GW間[応答]）: commId=" + commId);
                Long realDealHistoryUid = null;
                if (getRealDealHistoryEntity() != null) {
                    realDealHistoryUid = getRealDealHistoryEntity().getRealDealHistoryUid();
                }
                PaymentLogicCreditCommons.insertResponseHistoryReal(
                    paymentRequest,
                    paymentResponse,
                    getCommId(),
                    realDealHistoryUid,
                    getOriginalRealDealHistoryEntity(),
                    getAuthoryAdviceRealDealHistoryEntity(),
                    getClientCompanyUser(),
                    commonRequestHistoryEntity,
                    getTenantSession());
            }

            return paymentResponse;
        } catch (HibernateException e) {
            logger.log(getDbErrorCd(), e);
            paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
                getDbErrorCd());
            return paymentResponse;
        } catch (PaymentException e) {
            logger.log(e);
            paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
                e.getErrorCode());
            return paymentResponse;
        } finally {
            logger.info(END_LOGIC_MESSAGE + getClass().getSimpleName());
        }
    }

    /**
     * <p>
     * 決済種別を返す。
     * </p>
     *
     * @return 決済種別
     */
    protected abstract PaymentType getPaymentType();

    /**
     * <p>
     * 決済手段を返す。
     * </p>
     *
     * @return 決済手段
     */
    protected abstract PaymentWay getPaymentWay();

    /**
     * <p>
     * 操作種別を返す。
     * </p>
     *
     * @return 操作種別
     */
    protected abstract OperateType getOperateType();

    /**
     * <p>
     * 対面取引状態を返す。
     * </p>
     * 必要なAPIではOverrideして使用すること
     *
     * @return 対面取引状態
     */
    protected RealDealStatus getRealDealStatus() {
        throw new FatalException();
    }

    /**
     * <p>
     * 取引種別を返す。
     * </p>
     *
     * @return 取引種別
     */
    protected abstract DealType getDealType();

    /**
     * <p>
     * 決済共通レスポンス情報（必須項目）の設定。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected abstract void initPaymentResponse(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse);

    /**
     * <p>
     * 決済共通レスポンス情報（商品コード）の設定（返品、承認後売上）。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setPaymentResponseCmdCode(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {
    }

    /**
     * <p>
     * クレジット決済ロジックコア。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 決済サービス例外
     */
    protected abstract void executeLogic(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) throws PaymentException;

    /**
     * <p>
     * 入力パラメータチェック。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @return 決済サービスエラーコード
     */
    protected abstract String validateParam(PaymentRequest paymentRequest);

    /**
     * <p>
     * 指定の端末情報が存在しない場合、各機能のエラーコードを返す。
     * </p>
     *
     * @return エラーコード
     */
    protected abstract String getCheckTerminalInfoErrorCode();

    /**
     * <p>
     * 指定のクレジット端末の利用開始日が不正な場合、各機能のエラーコードを返す。
     * </p>
     *
     * @return エラーコード
     */
    protected abstract String getCheckTerminalUseStartErrorCode();

    /**
     * <p>
     * 指定のクレジット端末の利用終了が不正な場合、各機能のエラーコードを返す。
     * </p>
     *
     * @return エラーコード
     */
    protected abstract String getCheckTerminalUseEndErrorCode();

    /**
     * <p>
     * 取引履歴の挿入処理で一意制約エラーが発生した場合、各機能のエラーコードを返す。
     * </p>
     *
     * @return エラーコード
     */
    protected abstract String getInsettDealHistoryUniqueConstraintErrorCode();

    /**<p>
     * DBエラーコードの取得。
     * </p>
     *
     * @return DBエラーコード
     */
    protected abstract String getDbErrorCd();

    /**
     * <p>
     * 決済共通レスポンスのHeader設定。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseCommon(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {

        // 決済種別コード (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.PAYMENT_TYPE,
            paymentRequest.getHeader().getPaymentType());

        // 決済手段コード (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.PAYMENT_MEANS,
            paymentRequest.getHeader().getPaymentMeans());

        // 操作種別コード (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.OPERATION_TYPE,
            paymentRequest.getHeader().getOperationType());

        // 端末識別番号(TID) (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMINAL_ID,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMINALID));

        // センタ処理時刻
        paymentResponse.putValue(PaymentResponse.Keys.Credit.CENTERPROCTIME,
            DateUtility.getCurrentDateYYYYMMDDHHMMSS());
    }

    /**
     * <p>
     * 決済共通リクエストより決済共通レスポンスの必須項目設定。
     * (オーソリ売上、オーソリ予約、売上（ギャザリング）)
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseMandatoryForAuth(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {

        // Header設定
        setResponseCommon(paymentRequest, paymentResponse);

        // カード番号 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.CARDNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN));

        // 取引金額 (決済共通リクエスト)
        // ※Caps接続した場合はCapsレスポンスより、以外の場合は決済共通リクエストより設定する
        paymentResponse.putValue(PaymentResponse.Keys.Credit.AMOUNT,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT));

        // 有効期限 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.EXPIRATIONDATE,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.EXPIRATIONDATE));

        // 商品コード (決済共通リクエスト)
        if (StringUtils.isNotEmpty(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS))) {
            // 決済共通リクエストに当項目がありの場合は設定する。
            paymentResponse.putValue(PaymentResponse.Keys.Credit.CMDTCODE,
                paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS));
        }

        // POSデータコード (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.POSDATACODE,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.POSDATACODE));

        // 国内使用予約域－端末処理通番 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREATERMPROCNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMPROCNO));

        // 国内使用予約域－支払区分 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREAPAYMODE,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE));

        // 国内使用予約域－分割回数 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREAINSTALLCOUNT,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.INSTALLMENTSTIMES));

        // 国内使用予約域－支払開始月 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREAPAYSTARTMONTH,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYSTARTMONTH));

        // POSレシート番号 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.POSRECEIPTNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO));

        // 現地取引日時
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALDEALDATE,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE));
    }

    /**
     * <p>
     * 決済共通リクエストより決済共通レスポンスの必須項目設定。
     * (オーソリアドバイス（取引承認）)
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseMandatoryForAuthoryAdvice(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {

        // Header設定
        setResponseCommon(paymentRequest, paymentResponse);

        // POSデータコード (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.POSDATACODE,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.POSDATACODE));

        // 国内使用予約域－端末処理通番 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREATERMPROCNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMPROCNO));

        // 国内使用予約域－承認番号 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREAAPPROVENO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.APPROVENO));

        // 国内使用予約域－伝票番号 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREASLIPNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.SALENUM));

        // POSレシート番号 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.POSRECEIPTNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO));

        // 現地取引日時
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALDEALDATE,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE));

        // 元取引日 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.DEALDATECANCELED,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.DEALDATECANCELED));

        // 元端末識別番号(TID) (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMINALIDCANCELED,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMINALIDCANCELED));
    }

    /**
     * <p>
     * 決済共通リクエストより決済共通レスポンスの必須項目設定。
     * (売上取消、取消（ギャザリング）)
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseMandatoryForCancel(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {

        // Header設定
        setResponseCommon(paymentRequest, paymentResponse);

        // POSデータコード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.POSDATACODE,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.POSDATACODE));

        // 国内使用予約域－端末処理通番
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREATERMPROCNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMPROCNO));

        // 国内使用予約域－伝票番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREASLIPNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.SALENUM));

        // POSレシート番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.POSRECEIPTNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO));

        // 元取引日
        paymentResponse.putValue(PaymentResponse.Keys.Credit.DEALDATECANCELED,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.DEALDATECANCELED));

        // 元端末識別番号(TID)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMINALIDCANCELED,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMINALIDCANCELED));

        // 現地取引日時
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALDEALDATE,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE));
    }

    /**
     * <p>
     * 決済共通リクエストより決済共通レスポンスの必須項目設定。
     * (要求取消、銀聯 要求取消)
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseMandatoryForRequestCancel(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {

        // Header設定
        setResponseCommon(paymentRequest, paymentResponse);

        // 国内使用予約域－端末処理通番 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREATERMPROCNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMPROCNO));

        // 国内使用予約域－伝票番号 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREASLIPNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.SALENUM));

        // POS番号 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.POSNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.POSNO));

        // POSレシート番号 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.POSRECEIPTNO,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO));

        // 元取引日 (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.DEALDATECANCELED,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.DEALDATECANCELED));

        // 元端末識別番号(TID) (決済共通リクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMINALIDCANCELED,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMINALIDCANCELED));

        // 現地取引日時
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALDEALDATE,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE));

    }

    /**
     * <p>
     * 接続モジュールリクエストより決済共通レスポンスの任意項目設定(オーソリ売上)。
     * </p>
     *
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseBeforeCallingExternalForAuth(CapsRequestAuthory capsRequestAuthory,
        PaymentResponse paymentResponse) {

        // 被仕向会社コード (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.INDCCOMPCODE,
            capsRequestAuthory.getIndcCompCode());

        // 取引金額
        paymentResponse.putValue(PaymentResponse.Keys.Credit.AMOUNT,
            capsRequestAuthory.getAmount());

        // 商品コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.CMDTCODE,
            capsRequestAuthory.getCmdtCode());

        // 加盟店業種コード (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORETYPECODE,
            capsRequestAuthory.getMbrStoreTypeCode());

        // 加盟店会社コード (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORECOMPCODE,
            capsRequestAuthory.getMbrStoreCompCode());

        // 加盟店端末番号 (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORETERMNO,
            capsRequestAuthory.getMbrStoreTermNo());

        // 加盟店番号 (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
            capsRequestAuthory.getMbrStoreNo());

        // 取引履歴より決済共通レスポンスの項目設定
        setResponseFromDealHistory(paymentResponse);
    }

    /**
     * <p>
     * 決済共通レスポンスの必須項目設定(オーソリアドバイス(取引承認)、オーソリアドバイス(取引拒否(1st))、
     * オーソリアドバイス(取引拒否(2nd)))。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseForAuthoryAdvice(PaymentResponse paymentResponse) {
        // 呼ばれない、実装不要
        throw new FatalException();
    }

    /**
     * <p>
     * 元取引の対面取引履歴より決済共通レスポンスの必須項目設定
     * (オーソリアドバイス（取引承認）、オーソリアドバイス (取引拒否(2nd)))。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseByOriginalDealForAuthoryAdvice(
        PaymentResponse paymentResponse) {

        // 元取引の対面取引履歴
        RealDealHistoryEntity originalRealDealHistoryEntity = getOriginalRealDealHistoryEntity();

        if (originalRealDealHistoryEntity == null) {
            return;
        }

        // レシート印字用カード会社名
        paymentResponse.putValue(PaymentResponse.Keys.Credit.RECEIPTCOMPANYNAME,
            originalRealDealHistoryEntity.getCreditCardCoEntity().getReceiptCreditCardCoName());

        // カード番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.CARDNO,
            decryptPan(getOriginalRealDealHistoryEntity().getCardNoEncryption()));

        // 有効期限
        paymentResponse.putValue(PaymentResponse.Keys.Credit.EXPIRATIONDATE,
            originalRealDealHistoryEntity.getExpirationDate());

        // 国内使用予約域－支払区分
        paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREAPAYMODE,
            String.valueOf(originalRealDealHistoryEntity.getCreditPaymentTypeUid()));

        // 国内使用予約域－分割回数
        if (originalRealDealHistoryEntity.getDomesticPayInstallmentCnt() != null) {
            paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREAINSTALLCOUNT,
                String.valueOf(originalRealDealHistoryEntity.getDomesticPayInstallmentCnt()));
        }

        // 国内使用予約域－支払開始月
        if (originalRealDealHistoryEntity.getDomesticPayStartMonth() != null) {
            paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREAPAYSTARTMONTH,
                String.valueOf(originalRealDealHistoryEntity.getDomesticPayStartMonth()));
        }
    }

    /**
     * <p>
     * 接続モジュールリクエストより決済共通レスポンスの任意項目設定(オーソリアドバイス（取引承認）)。
     * </p>
     *
     * @param capsRequest 接続モジュールリクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseBeforeCallingExternalForAuthoryAdvice(
        CapsRequestAuthoryAdvice capsRequest,
        PaymentResponse paymentResponse) {

        // 被仕向会社コード (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.INDCCOMPCODE,
            capsRequest.getIndcCompCode());

        // 取引金額
        paymentResponse.putValue(PaymentResponse.Keys.Credit.AMOUNT,
            capsRequest.getAmount());

        // 商品コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.CMDTCODE,
            capsRequest.getCmdtCode());

        // 加盟店業種コード (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORETYPECODE,
            capsRequest.getMbrStoreTypeCode());

        // 加盟店会社コード (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORECOMPCODE,
            capsRequest.getMbrStoreCompCode());

        // 加盟店端末番号 (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORETERMNO,
            capsRequest.getMbrStoreTermNo());

        // 加盟店番号 (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
            capsRequest.getMbrStoreNo());

        // アクションコード (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.ACTIONCD,
            capsRequest.getActionCodeJcn());

        // 国内レスポンスコード (Capsリクエスト)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.DOMESTICRESPONSECD,
            capsRequest.getLocalRespCode());
    }

    /**
     * <p>
     * 接続モジュールリクエストと元取引情報より決済共通レスポンスの任意項目設定(売上取消)。
     * </p>
     *
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseBeforeCallingExternalForCancel(CapsRequestAuthory capsRequestAuthory,
        PaymentResponse paymentResponse) {

        if (getOriginalRealDealHistoryEntity() != null) {
            // 共通設定
            setResponseBeforeCallingExternalForCancelCommon(paymentResponse);
        }

        // 加盟店番号 (Capsリクエスト)
        // 外部サービスの呼び出しを行う場合：{CAPSリクエスト.加盟店番号}
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
            capsRequestAuthory.getMbrStoreNo());
    }

    /**
     * <p>
     * 元取引情報より決済共通レスポンスの任意項目設定(売上取消)。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseBeforeCallingExternalForCancel(PaymentResponse paymentResponse) {

        if (getOriginalRealDealHistoryEntity() != null) {

            // 共通設定
            setResponseBeforeCallingExternalForCancelCommon(paymentResponse);

            // 加盟店番号
            // 外部サービスの呼び出しを行わない場合：元取引の《対面取引履歴》. 加盟店番号
            paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
                getOriginalRealDealHistoryEntity().getMemberStoreNo());
        }
    }

    /**
     * <p>
     * 元取引情報より決済共通レスポンスの任意項目設定(売上取消)共通設定。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseBeforeCallingExternalForCancelCommon(PaymentResponse paymentResponse) {

        // 被仕向会社コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.INDCCOMPCODE,
            getOriginalRealDealHistoryEntity().getDstCoCdMemStoreCoCd());

        // レシート印字用カード会社名
        paymentResponse.putValue(PaymentResponse.Keys.Credit.RECEIPTCOMPANYNAME,
            getOriginalRealDealHistoryEntity().getCreditCardCoEntity().getReceiptCreditCardCoName());

        // 商品コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.CMDTCODE,
            getOriginalRealDealHistoryEntity().getItemCd());

        // 加盟店業種コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORETYPECODE,
            getOriginalRealDealHistoryEntity().getMemberStoreCategoryCd());

        // 加盟店会社コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORECOMPCODE,
            getOriginalRealDealHistoryEntity().getMemberStoreCompanyCd());

        // 加盟店端末番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORETERMNO,
            getOriginalRealDealHistoryEntity().getMemberStoreTerminalNo());

        // カード番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.CARDNO,
            decryptPan(getOriginalRealDealHistoryEntity().getCardNoEncryption()));

        // 取引金額
        if (getOriginalRealDealHistoryEntity().getDealAmountResponse() != null) {
            paymentResponse.putValue(PaymentResponse.Keys.Credit.AMOUNT,
                getOriginalRealDealHistoryEntity().getDealAmountResponse().toString());
        }

        // 有効期限
        paymentResponse.putValue(PaymentResponse.Keys.Credit.EXPIRATIONDATE,
            getOriginalRealDealHistoryEntity().getExpirationDate());

        // 国内使用予約域－支払区分
        if (getOriginalRealDealHistoryEntity().getCreditPaymentTypeUid() != null) {
            paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREAPAYMODE,
                getOriginalRealDealHistoryEntity().getCreditPaymentTypeUid().toString());
        }

        // 国内使用予約域－分割回数
        if (getOriginalRealDealHistoryEntity().getDomesticPayInstallmentCnt() != null) {
            paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREAINSTALLCOUNT,
                getOriginalRealDealHistoryEntity().getDomesticPayInstallmentCnt().toString());
        }

        // 国内使用予約域－支払開始月
        if (getOriginalRealDealHistoryEntity().getDomesticPayStartMonth() != null) {
            paymentResponse.putValue(PaymentResponse.Keys.Credit.LOCALUSEDRESRVAREAPAYSTARTMONTH,
                getOriginalRealDealHistoryEntity().getDomesticPayStartMonth().toString());
        }
    }

    /**
     * <p>
     * 接続モジュールレスポンスより決済共通レスポンスの任意項目設定(オーソリ（IC認証要求）、オーソリ売上)。
     * </p>
     *
     * @param capsResponseAuthory 接続モジュールレスポンス
     * @param cardMedia ICカード取引チェック
     * @param paymentResponse 決済共通レスポンス
     * @param resultCd 結果コード
     */
    protected void setResponseAfterCallingExternalForAuth(CapsResponseAuthory capsResponseAuthory,
        PaymentResponse paymentResponse, int cardMedia, String resultCd) {

        // 結果コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
            resultCd);

        if (capsResponseAuthory != null) {
            // 取引金額
            paymentResponse.putValue(PaymentResponse.Keys.Credit.AMOUNT,
                capsResponseAuthory.getAmount());

            // 精査日
            paymentResponse.putValue(PaymentResponse.Keys.Credit.SCRTDATE,
                capsResponseAuthory.getScrtDate());

            // 承認コード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.APPROVECODE,
                capsResponseAuthory.getApproveCode());

            // 加盟店番号
            paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
                capsResponseAuthory.getMbrStoreNo());

            // 端末出力データ
            String termOutputData = capsResponseAuthory.getTermOutputData();

            // 端末出力データ－カナ氏名フラグ
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAKANANAMEFLAG,
                CapsResponseAuthory.getTermOutputDataKanaNameFlag(termOutputData));

            // 端末出力データ－カナ氏名
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAKANANAME,
                CapsResponseAuthory.getTermOutputDataKanaName(termOutputData));

            // 端末出力データ－メッセージフラグ
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAMSGFLAG,
                CapsResponseAuthory.getTermOutputDataMsgFlag(termOutputData));

            // 端末出力データ－表示テキスト1行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAEXPTXT1,
                CapsResponseAuthory.getTermOutputDataExpTxt1(termOutputData));

            // 端末出力データ－表示テキスト2行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAEXPTXT2,
                CapsResponseAuthory.getTermOutputDataExpTxt2(termOutputData));

            // 端末出力データ－印字テキスト1行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAPRTTXT1,
                CapsResponseAuthory.getTermOutputDataPrtTxt1(termOutputData));

            // 端末出力データ－印字テキスト2行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAPRTTXT2,
                CapsResponseAuthory.getTermOutputDataPrtTxt2(termOutputData));

            // 端末出力データ－印字テキスト3行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAPRTTXT3,
                CapsResponseAuthory.getTermOutputDataPrtTxt3(termOutputData));

            // システムトレースオーディットナンバ
            paymentResponse.putValue(PaymentResponse.Keys.Credit.SYSTEMSTRACEAUDITNUMBER,
                capsResponseAuthory.getSta());

            // アクションコード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.ACTIONCD,
                capsResponseAuthory.getActionCode());

            // 国内レスポンスコード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.DOMESTICRESPONSECD,
                capsResponseAuthory.getLocalRespCode());

            // ICカードによる取引の場合
            if (CardMedia.IC.getCode() == cardMedia) {

                // ICカード関連データ長
                paymentResponse.putValue(PaymentResponse.Keys.Credit.ICCARDDATASIZE,
                    capsResponseAuthory.getiCCardDataSize());

                // ICカード関連データ
                paymentResponse.putValue(PaymentResponse.Keys.Credit.ICCARDDATA,
                    capsResponseAuthory.getiCCardData());
            }
        }
    }

    /**
     * <p>
     * 接続モジュールレスポンスより決済共通レスポンスの任意項目設定(オーソリアドバイス（取引承認）)。
     * </p>
     *
     * @param capsResponse 接続モジュールレスポンス
     * @param paymentResponse 決済共通レスポンス
     * @param resultCd 結果コード
     */
    protected void setResponseAfterCallingExternalForAuthoryAdvice(
        CapsResponseAuthoryAdvice capsResponse,
        PaymentResponse paymentResponse, String resultCd) {

        // 結果コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
            resultCd);

        if (capsResponse != null) {
            // 取引金額
            paymentResponse.putValue(PaymentResponse.Keys.Credit.AMOUNT,
                capsResponse.getAmount());

            // 精査日
            paymentResponse.putValue(PaymentResponse.Keys.Credit.SCRTDATE,
                capsResponse.getScrtDate());

            // 承認コード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.APPROVECODE,
                capsResponse.getApproveCode());

            // 加盟店番号
            paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
                capsResponse.getMbrStoreNo());

            // 端末出力データ
            String termOutputData = capsResponse.getTermOutputData();

            // 端末出力データ－カナ氏名フラグ
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAKANANAMEFLAG,
                CapsResponseAuthory.getTermOutputDataKanaNameFlag(termOutputData));

            // 端末出力データ－カナ氏名
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAKANANAME,
                CapsResponseAuthory.getTermOutputDataKanaName(termOutputData));

            // 端末出力データ－メッセージフラグ
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAMSGFLAG,
                CapsResponseAuthory.getTermOutputDataMsgFlag(termOutputData));

            // 端末出力データ－表示テキスト1行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAEXPTXT1,
                CapsResponseAuthory.getTermOutputDataExpTxt1(termOutputData));

            // 端末出力データ－表示テキスト2行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAEXPTXT2,
                CapsResponseAuthory.getTermOutputDataExpTxt2(termOutputData));

            // 端末出力データ－印字テキスト1行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAPRTTXT1,
                CapsResponseAuthory.getTermOutputDataPrtTxt1(termOutputData));

            // 端末出力データ－印字テキスト2行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAPRTTXT2,
                CapsResponseAuthory.getTermOutputDataPrtTxt2(termOutputData));

            // 端末出力データ－印字テキスト3行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAPRTTXT3,
                CapsResponseAuthory.getTermOutputDataPrtTxt3(termOutputData));

            // ICカード関連データ長
            paymentResponse.putValue(PaymentResponse.Keys.Credit.ICCARDDATASIZE,
                capsResponse.getiCCardDataSize());

            // ICカード関連データ
            paymentResponse.putValue(PaymentResponse.Keys.Credit.ICCARDDATA,
                capsResponse.getiCCardData());

            // システムトレースオーディットナンバ
            paymentResponse.putValue(PaymentResponse.Keys.Credit.SYSTEMSTRACEAUDITNUMBER,
                capsResponse.getSta());
        }
    }

    /**
     * <p>
     * 接続モジュールレスポンスより決済共通レスポンスの任意項目設定(売上取消)。
     * </p>
     *
     * @param capsResponseAuthory 接続モジュールレスポンス
     * @param cardMedia ICカード取引チェック
     * @param paymentResponse 決済共通レスポンス
     * @param resultCd 結果コード
     */
    protected void setResponseAfterCallingExternalForCancel(CapsResponseAuthory capsResponseAuthory,
        PaymentResponse paymentResponse, int cardMedia, String resultCd) {

        // 結果コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
            resultCd);

        if (capsResponseAuthory != null) {

            // 精査日
            paymentResponse.putValue(PaymentResponse.Keys.Credit.SCRTDATE,
                capsResponseAuthory.getScrtDate());

            // 承認コード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.APPROVECODE,
                capsResponseAuthory.getApproveCode());

            // 加盟店番号
            paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
                capsResponseAuthory.getMbrStoreNo());

            // 端末出力データ
            String termOutputData = capsResponseAuthory.getTermOutputData();

            // 端末出力データ－カナ氏名フラグ
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAKANANAMEFLAG,
                CapsResponseAuthory.getTermOutputDataKanaNameFlag(termOutputData));

            // 端末出力データ－カナ氏名
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAKANANAME,
                CapsResponseAuthory.getTermOutputDataKanaName(termOutputData));

            // 端末出力データ－メッセージフラグ
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAMSGFLAG,
                CapsResponseAuthory.getTermOutputDataMsgFlag(termOutputData));

            // 端末出力データ－表示テキスト1行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAEXPTXT1,
                CapsResponseAuthory.getTermOutputDataExpTxt1(termOutputData));

            // 端末出力データ－表示テキスト2行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAEXPTXT2,
                CapsResponseAuthory.getTermOutputDataExpTxt2(termOutputData));

            // 端末出力データ－印字テキスト1行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAPRTTXT1,
                CapsResponseAuthory.getTermOutputDataPrtTxt1(termOutputData));

            // 端末出力データ－印字テキスト2行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAPRTTXT2,
                CapsResponseAuthory.getTermOutputDataPrtTxt2(termOutputData));

            // 端末出力データ－印字テキスト3行目
            paymentResponse.putValue(PaymentResponse.Keys.Credit.TERMOUTPUTDATAPRTTXT3,
                CapsResponseAuthory.getTermOutputDataPrtTxt3(termOutputData));

            // システムトレースオーディットナンバ
            paymentResponse.putValue(PaymentResponse.Keys.Credit.SYSTEMSTRACEAUDITNUMBER,
                capsResponseAuthory.getSta());

            // アクションコード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.ACTIONCD,
                capsResponseAuthory.getActionCode());

            // 国内レスポンスコード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.DOMESTICRESPONSECD,
                capsResponseAuthory.getLocalRespCode());

            // ICカードによる取引の場合
            if (CardMedia.IC.getCode() == cardMedia) {
                // ICカード関連データ長
                paymentResponse.putValue(PaymentResponse.Keys.Credit.ICCARDDATASIZE,
                    capsResponseAuthory.getiCCardDataSize());

                // ICカード関連データ
                paymentResponse.putValue(PaymentResponse.Keys.Credit.ICCARDDATA,
                    capsResponseAuthory.getiCCardData());
            }

        }
    }

    /**
     * <p>
     * 接続モジュールレスポンスより決済共通レスポンスの任意項目設定(要求取消、銀聯 要求取消)。
     * </p>
     *
     * @param capsResponse 接続モジュールレスポンス
     * @param paymentResponse 決済共通レスポンス
     * @param resultCd 結果コード
     */
    protected void setResponseAfterCallingExternalForRequestCancel(CapsResponseBase capsResponse,
        PaymentResponse paymentResponse, String resultCd) {

        // 結果コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE, resultCd);

        if (capsResponse != null) {

            // 精査日
            paymentResponse.putValue(PaymentResponse.Keys.Credit.SCRTDATE,
                capsResponse.getScrtDate());

            // 承認コード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.APPROVECODE,
                capsResponse.getApproveCode());

            // 加盟店番号
            paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
                capsResponse.getMbrStoreNo());

            // アクションコード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.ACTIONCD,
                capsResponse.getActionCode());

            // 国内レスポンスコード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.DOMESTICRESPONSECD,
                capsResponse.getLocalRespCode());
        }
    }

    /**
     * <p>
     * 決済共通レスポンスにレジクーポン情報を設定する。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseCouponInfo(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {

        // レジクーポン情報の設定
        String cardNo =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN);
        if (StringUtils.isEmpty(cardNo)) {
            // 取消系処理の場合、決済共通リクエストのカード番号がnullのため、
            // 元取引の対面取引履歴のカード番号(暗号化)より取得する。
            cardNo =
                decryptPan(originalRealDealHistoryEntity.getCardNoEncryption());
        }

        String amount =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT);

        if (!PaymentValidators.NOT_EMPTY.validate(amount)) {
            amount = "0";
        }

        String settlementInterlockingUniqueNo =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO);
        CashRegisterCoupon.addCouponInfo(paymentRequest,
            paymentResponse,
            cardNo,
            amount,
            null,
            settlementInterlockingUniqueNo,
            getTenantSession());
    }

    /**
     * <p>
     * 取引履歴より決済共通レスポンスの項目設定。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseFromDealHistory(PaymentResponse paymentResponse) {

        // レシート印字用カード会社名
        if (getRealDealHistoryEntity() != null) {
            paymentResponse.putValue(PaymentResponse.Keys.Credit.RECEIPTCOMPANYNAME,
                getRealDealHistoryEntity().getCreditCardCoEntity().getReceiptCreditCardCoName());
        }
    }

    /**
     * <p>元取引情報の存在チェック、状態チェック、物理ロック。</p>
     *
     * @param paymentWay 決済手段
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービスエラー
     */
    protected void checkOriginalDealAndLockOriginalRealDeal(
        PaymentWay paymentWay, PaymentRequest paymentRequest) throws PaymentException {

        /* 対面取引・元取引情報の存在チェック、物理ロック */

        // リクエストで要求された取引情報が正当なものか確認する
        // 元取引情報（対面取引履歴）を検索
        RealDealHistoryEntity originalRealDealHistoryEntity = getOriginalRealDealHistory(
            paymentWay, paymentRequest);

        // リクエストで値が設定されている項目は、問い合わせ結果と同一情報かチェックする。
        validateOptionalItem(paymentRequest, originalRealDealHistoryEntity);

        // 元取引情報から対面取引UIDを取得
        Long realDealUid = originalRealDealHistoryEntity.getRealDealUid();

        if (realDealUid == null) {
            // 運用上想定ありえない為、システムエラー(phase1では登録されない可能性がある為、ラッパーオブジェクト)
            logger.info("元取引に紐づく、対面取引履歴.対面取引UIDがNullです。");
            // TODO #489 エラーコードは確認後、変更予定
            throw new PaymentException(getDbErrorCd());
        }

        try {
            // トランザクションの開始
            beginTenantTransaction();

            // 対面取引情報を取得（物理ロック）
            RealDealDao realDealDao = new RealDealDao(getTenantSession());
            RealDealEntity realDealEntity = getAndLockRealDeal(realDealDao, realDealUid);

            // 対面取引が取引できる状態かチェック
            checkStateOriginalRealDeal(realDealEntity, originalRealDealHistoryEntity);

            // チェックが問題無ければ、
            // ロック中に更新
            updateLockRealDeal(realDealDao, realDealEntity, true, null);

            // 元取引の対面取引履歴情報の保持
            setOriginalRealDealHistoryEntity(originalRealDealHistoryEntity);

            // コミット
            commitTenantTransaction();
        } finally {
            rollbackTenantTransaction(); // コミットされてなければロールバックする
        }
    }

    /**
     * <p>元取引情報の存在チェック、状態チェック。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param operateTypeList 処理対象の操作種別のリスト（元取引情報の操作種別とのチェックに使用する）
     * @throws PaymentException 決済サービスエラー
     */
    protected void checkOriginalDeal(
        PaymentRequest paymentRequest,
        List<OperateType> operateTypeList) throws PaymentException {

        /* 元取引情報の状態チェック */

        try {
            // 元取引の状態を確認するため、元取引を再読み込みする
            // 元取引情報（対面取引履歴）を検索
            RealDealHistoryDao realDealHistoryDao = new RealDealHistoryDao(getTenantSession());
            RealDealHistoryEntity originalRealDealHistoryEntity =
                getRealDealHistory(realDealHistoryDao, getOriginalRealDealHistoryEntity().getRealDealHistoryUid());

            // リクエストで値が設定されている項目は、問い合わせ結果と同一情報かチェックする。
            validateOptionalItem(paymentRequest, originalRealDealHistoryEntity);

            // 対面取引履歴が取引できる状態かチェック
            checkStateOriginalRealDealHistory(realDealEntity, originalRealDealHistoryEntity,
                paymentRequest, operateTypeList);
        } catch (PaymentException e) {
            // 対面取引がロック済みの場合、ロックフラグを解除する。
            updateUnLockRealDeal(getRealDealEntity(), getRealDealHistoryEntity());

            // 例外を再スロー
            throw e;
        }
    }

    /**
     * <p>元取引情報（対面取引履歴）の存在チェック。</p>
     *
     * @param paymentWay 決済手段
     * @param paymentRequest 決済共通リクエスト
     * @return 元取引履歴
     * @throws PaymentException 決済サービスエラー
     */
    private RealDealHistoryEntity getOriginalRealDealHistory(PaymentWay paymentWay,
        PaymentRequest paymentRequest) throws PaymentException {

        // 各APIのエラーコードを取得
        String[] errCode = getValidateOriginalRealDealHistoryExistError();

        // 元端末識別番号
        String terminalId = paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMINALIDCANCELED);
        // 伝票番号
        String termprocNo = paymentRequest.getValue(PaymentRequest.Keys.Credit.SALENUM);
        // 元取引日
        String dealDateCanceled = paymentRequest.getValue(PaymentRequest.Keys.Credit.DEALDATECANCELED);

        // [元端末識別番号]、[伝票番号]、[元取引日]が《対面取引履歴》に存在するか問合せ
        RealDealHistoryDao realDealHistoryDao = new RealDealHistoryDao(getTenantSession());
        List<RealDealHistoryEntity> originalRealDealHistoryList =
            realDealHistoryDao.getOriginalRealDealHistoryList(paymentWay.getUid(),
                terminalId,
                termprocNo,
                dealDateCanceled);

        if (originalRealDealHistoryList.size() == 0) {
            // 元取引情報が0件の場合。
            throw new PaymentException(errCode[0]);
        }

        if (1 < originalRealDealHistoryList.size()) {
            // 元取引情報が2件以上の場合。
            throw new PaymentException(errCode[1]);
        }

        return originalRealDealHistoryList.get(0);
    }

    /**
     * <p>対面取引の取得（物理）と存在チェック。</p>
     *
     * @param realDealDao RealDealDao
     * @param realDealUid 対面取引UID
     * @return 対面取引
     * @throws PaymentException 決済サービスエラー
     */
    private RealDealEntity getAndLockRealDeal(RealDealDao realDealDao,
        Long realDealUid) throws PaymentException {

        RealDealEntity realDealEntity = realDealDao.getAndLock(
            RealDealEntity.class, realDealUid);

        return realDealEntity;
    }

    /**
     * <p>対面取引履歴の取得と存在チェック。</p>
     *
     * @param realDealHistoryDao RealDealHistoryDao
     * @param realDealHistoryUid 対面取引履歴UID
     * @return 対面取引履歴
     * @throws PaymentException 決済サービスエラー
     */
    private RealDealHistoryEntity getRealDealHistory(RealDealHistoryDao realDealHistoryDao,
        Long realDealHistoryUid) throws PaymentException {

        // 各APIのエラーコードを取得
        String[] errCode = getValidateOriginalRealDealHistoryExistError();

        RealDealHistoryEntity realDealHistoryEntity = realDealHistoryDao.get(
            RealDealHistoryEntity.class, realDealHistoryUid);

        if (realDealHistoryEntity == null) {
            throw new PaymentException(errCode[0]);
        }

        return realDealHistoryEntity;
    }

    /**
     * <p>対面取引履歴が取引できる状態かチェック。</p>
     *
     * @param realDealEntity 元取引情報の対面取引履歴にひもづく対面取引
     * @param originalRealDealHistoryEntity 元取引情報の対面取引履歴
     * @param paymentRequest 決済共通リクエスト
     * @param operateTypeList 処理対象の操作種別のリスト（元取引情報の操作種別とのチェックに使用する）
     * @throws PaymentException Exception
     */
    protected void checkStateOriginalRealDealHistory(
        RealDealEntity realDealEntity,
        RealDealHistoryEntity originalRealDealHistoryEntity,
        PaymentRequest paymentRequest, List<OperateType> operateTypeList) throws PaymentException {

        // 各APIのエラーコードを取得
        String[] errCode = getValidateOriginalRealDealHistoryStateError();

        // 元取引情報の操作種別が対象の操作種別であるか
        checkOperateType(originalRealDealHistoryEntity.getOperateTypeUid(),
            operateTypeList, errCode[0]);

        // 元取引の対面取引履歴情報の保持
        setOriginalRealDealHistoryEntity(originalRealDealHistoryEntity);
    }

    /**
     * <p>操作種別が対象の操作種別であるかチェック。</p>
     *
     * @param targetOperateTypeUid チェック対象の操作種別
     * @param operateTypeList 処理対象の操作種別のリスト（チェック対象の操作種別とのチェックに使用する）
     * @param errCode チェック対象の操作種別が対象の操作種別でない場合に例外に設定するエラーコード
     * @throws PaymentException Exception
     */
    protected void checkOperateType(
        Integer targetOperateTypeUid,
        List<OperateType> operateTypeList, String errCode) throws PaymentException {

        boolean checkFlg = false;
        // チェック対象の操作種別が対象の操作種別であるか
        for (OperateType operateType : operateTypeList) {
            if (targetOperateTypeUid == operateType.getUid()) {
                checkFlg = true;
                break;
            }
        }
        if (!checkFlg) {
            throw new PaymentException(errCode);
        }
    }

    /**
     * <p>結果コードが正常値、且つ結果状態が「成功」であるか。</p>
     *
     * @param resultCd 結果コード
     * @param dealResultStatus 結果状態
     * @param errCode （結果コードが正常値、且つ結果状態が「成功」）でない場合に例外に設定するエラーコード
     * @throws PaymentException Exception
     */
    protected void checkResultCdAndDealResultStatus(
        String resultCd, Integer dealResultStatus, String errCode) throws PaymentException {

        // 元取引情報の結果コードが正常値、且つ結果状態が「成功」であるか
        if (!PaymentErrorCode.isSuccess(resultCd)
            || DealResultStatus.SUCCESS.getUid() != dealResultStatus) {
            // 結果コード=”正常値”以外
            // あるいは取引結果状態=”成功”以外の場合
            throw new PaymentException(errCode);
        }
    }

    /**
     * <p>取消済みかチェック。</p>
     *
     * @param revokeFlg 要求取消フラグ
     * @param errCode 要求取消フラグが取消済み(true)の場合に例外に設定するエラーコード
     * @throws PaymentException Exception
     */
    protected void checkRevokeFlg(
        Boolean revokeFlg, String errCode) throws PaymentException {

        if (revokeFlg == null) {
            // 運用上想定ありえない為、システムエラー(phase1では登録されない可能性がある為、ラッパーオブジェクト)
            logger.info("元取引に紐づく、対面取引履歴.要求取消フラグがNullです。");
            // TODO #489 エラーコードは確認後、変更予定
            throw new PaymentException(getDbErrorCd());
        }

        // 取消済みか
        if (revokeFlg) {
            throw new PaymentException(errCode);
        }
    }

    /**
     * <p>CAPS送信済みフラグが正しく設定されているか（NULLの場合にエラー）。</p>
     *
     * @param capsSentFlg CAPS送信済フラグ
     * @throws PaymentException Exception
     */
    protected void checkCapsSentFlg(Boolean capsSentFlg) throws PaymentException {
        if (capsSentFlg == null) {
            // 運用上想定ありえない為、システムエラー(phase1では登録されない可能性がある為、ラッパーオブジェクト)
            logger.info("元取引に紐づく、対面取引履歴.CAPS送信済みフラグがNullです。");
            // TODO #489 エラーコードは確認後、変更予定
            throw new PaymentException(getDbErrorCd());
        }
    }

    /**
     * <p>対面取引が取引できる状態かチェック。</p>
     *
     * @param realDealEntity 対面取引
     * @param originalRealDealHistoryEntity 元取引情報の対面取引履歴
     * @throws PaymentException Exception
     */
    protected void checkStateOriginalRealDeal(
        RealDealEntity realDealEntity,
        RealDealHistoryEntity originalRealDealHistoryEntity) throws PaymentException {

        // 各APIのエラーコードを取得
        String[] errCode = getValidateOriginalRealDealStateError();

        // ロック中でないか
        checkLockedOriginalRealDeal(realDealEntity, errCode[0]);

        // オーソリアドバイスの取引が行われていないか（最終成功アドバイスがNullであるか）
        checkLastSuccessAdviceRealDealHistory(realDealEntity, errCode[2]);
    }

    /**
     * <p>対面取引のロックフラグが未ロックであるか確認する。</p>
     *
     * @param realDealEntity 対面取引
     * @param errCode エラーコード
     * @throws PaymentException Exception
     */
    protected void checkLockedOriginalRealDeal(RealDealEntity realDealEntity,
        String errCode) throws PaymentException {
          // ロック中でないか
        if (realDealEntity.isLock()) {
            throw new PaymentException(errCode);
        }
    }

    /**
     * <p>対面取引の最終成功操作が元取引であるか確認する。</p>
     *
     * @param realDealEntity 対面取引
     * @param originalRealDealHistoryEntity 元取引情報の対面取引履歴
     * @param errCode エラーコード
     * @throws PaymentException Exception
     */
    protected void checkLastSuccessOperationRealDealHistory(RealDealEntity realDealEntity,
        RealDealHistoryEntity originalRealDealHistoryEntity,
        String errCode) throws PaymentException {
        // 元取引が最終成功操作であるか
        RealDealHistoryEntity lastSuccessOperationRealDealHistoryEntity =
            realDealEntity.getLastSuccessOperationRealDealHistoryEntity();
        if (lastSuccessOperationRealDealHistoryEntity == null
            ||
            originalRealDealHistoryEntity.getRealDealHistoryUid()
            != lastSuccessOperationRealDealHistoryEntity.getRealDealHistoryUid()) {
            throw new PaymentException(errCode);
        }
    }

    /**
     * <p>オーソリアドバイスの取引が行われていないか。</p>
     *
     * @param realDealEntity 対面取引
     * @param errCode エラーコード
     * @throws PaymentException Exception
     */
    protected void checkLastSuccessAdviceRealDealHistory(RealDealEntity realDealEntity,
        String errCode) throws PaymentException {
        // オーソリアドバイスの取引が行われていないか（最終成功アドバイスがNullであるか）
        if (realDealEntity.getLastSuccessAdviceRealDealHistoryEntity() != null) {
            throw new PaymentException(errCode);
        }
    }

    /**
     * <p>対面取引をロック中に更新。</p>
     *
     * @param realDealDao RealDealDao
     * @param realDealEntity 更新対象の対面取引
     * @param lock ロックフラグの更新値(null以外の場合設定する）
     * @param realDealHistoryEntity 最終操作_対面取引履歴UIDの更新値(null以外の場合設定する）
     */
    protected void updateLockRealDeal(RealDealDao realDealDao, RealDealEntity realDealEntity,
        Boolean lock, RealDealHistoryEntity realDealHistoryEntity) {

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        // ロックフラグ
        if (lock != null) {
            realDealEntity.setLock(lock);
        }

        // 最終操作_対面取引履歴UID
        if (realDealHistoryEntity != null) {
            realDealEntity.setLastOperationRealDealHistoryEntity(realDealHistoryEntity);
        }

        // 更新日時
        realDealEntity.setModifiedDate(now);
        // 更新ユーザ
        realDealEntity.setModifyUserEntity(getClientCompanyUser());

        // 取引の更新
        realDealDao.update(realDealEntity);

        // 取引の更新のために保持する。
        setRealDealEntity(realDealEntity);
    }

    /**
     * <p>対面取引を未ロックに更新。</p>
     *
     * @param realDealEntity 更新対象の対面取引
     * @param realDealHistoryEntity 自身の対面取引履歴
     */
    protected void updateUnLockRealDeal(
        RealDealEntity realDealEntity,
        RealDealHistoryEntity realDealHistoryEntity) {

        // 対面取引のロックフラグを立てた場合のみ、処理する。
        if (realDealEntity == null) {
            return;
        }

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        RealDealDao realDealDao = new RealDealDao(getTenantSession());

        // ロックフラグ
        realDealEntity.setLock(false);   // 未ロック

        // 最終成功操作・対面取引履歴UID
        // {結果コード}が成功の場合、対応する自身の対面取引履歴UID（要求取消以外の場合）
        String resultCd = null;
        if (realDealHistoryEntity != null) {
            resultCd = realDealHistoryEntity.getResultCd();
        }
        if (PaymentErrorCode.isSuccess(resultCd)) {
            realDealEntity.setLastSuccessOperationRealDealHistoryEntity(realDealHistoryEntity);
        }

        // 更新日時
        realDealEntity.setModifiedDate(now);
        // 更新ユーザ
        realDealEntity.setModifyUserEntity(getClientCompanyUser());

        // 対面取引の更新
        realDealDao.update(realDealEntity);

        // 通信履歴の出力（端末-GW間[応答]）のため保持する。
        setRealDealEntity(realDealEntity);
    }

    /**
     * <p>
     * 対面取引の取引結果更新。
     * (オーソリアドバイス(取引拒否(1st))、オーソリアドバイス(取引拒否(2nd)))
     * </p>
     *
     * @param realDealEntity 更新対象の対面取引
     * @param realDealHistoryEntity 自身の対面取引履歴
     */
    protected void updateRealDealAdvice(
        RealDealEntity realDealEntity,
        RealDealHistoryEntity realDealHistoryEntity) {

        // 対面取引のロックフラグを立てた場合のみ、処理する。
        if (realDealEntity == null) {
            return;
        }

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        RealDealDao realDealDao = new RealDealDao(getTenantSession());

        // ロックフラグ
        realDealEntity.setLock(false);   // 未ロック

        // 最終成功アドバイス_対面取引履歴UID
        // {結果コード}が成功の場合、対応する自身の対面取引履歴UID
        String resultCd = null;
        if (realDealHistoryEntity != null) {
            resultCd = realDealHistoryEntity.getResultCd();
        }
        if (PaymentErrorCode.isSuccess(resultCd)) {
            realDealEntity.setLastSuccessAdviceRealDealHistoryEntity(realDealHistoryEntity);
        }

        // 更新日時
        realDealEntity.setModifiedDate(now);
        // 更新ユーザ
        realDealEntity.setModifyUserEntity(getClientCompanyUser());

        // 対面取引の更新
        realDealDao.update(realDealEntity);

        // 通信履歴の出力（端末-GW間[応答]）のため保持する。
        setRealDealEntity(realDealEntity);
    }

    /**
     * <p>
     * 元取引任意項目チェック。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param originalRealDealHistoryEntity 対面取引履歴
     * @throws PaymentException Exception
     */
    protected void validateOptionalItem(PaymentRequest paymentRequest,
        RealDealHistoryEntity originalRealDealHistoryEntity) throws PaymentException {

        // 各APIのエラーコードを取得
        String[] errCode = getValidateOptionalItemError();

        // カード番号
        String cardNo = null;
        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN))) {
            cardNo = encryptPan(getSafePan(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN)));
            if (!cardNo.equals(originalRealDealHistoryEntity.getCardNoEncryption())) {
                throw new PaymentException(errCode[0]);
            }
        }

        // 取引金額
        String strAmount = paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT);
        if (PaymentValidators.NOT_EMPTY.validate(strAmount)) {
            Integer amount = Integer.parseInt(strAmount);
            if (!amount.equals(originalRealDealHistoryEntity.getDealAmountResponse())) {
                throw new PaymentException(errCode[1]);
            }
        }

        // 有効期限
        String expirationDate = paymentRequest.getValue(PaymentRequest.Keys.Credit.EXPIRATIONDATE);
        if (PaymentValidators.NOT_EMPTY.validate(expirationDate)) {
            if (!expirationDate.equals(originalRealDealHistoryEntity.getExpirationDate())) {
                throw new PaymentException(errCode[2]);
            }
        }

        // 支払区分
        String strPayMode = paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE);
        if (PaymentValidators.NOT_EMPTY.validate(strPayMode)) {
            Integer payMode = Integer.parseInt(strPayMode);
            if (!payMode.equals(originalRealDealHistoryEntity.getCreditPaymentTypeUid())) {
                throw new PaymentException(errCode[3]);
            }
        }

        // 元承認番号
        String approveNoCanceled =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.APPROVENOCANCELED);
        if (PaymentValidators.NOT_EMPTY.validate(approveNoCanceled)) {
            if (!approveNoCanceled.equals(originalRealDealHistoryEntity.getAuthorizationCd())) {
                throw new PaymentException(errCode[4]);
            }
        }

    }

    /**
     * <p>元取引情報（対面取引履歴）の存在チェックのエラーコード定義。</p>
     *
     * <pre>
     * String[0] 元取引（対面取引履歴）が0件
     * String[1] 元取引（対面取引履歴）が2件以上
     * </pre>
     *
     * @return エラーコード配列
     */
    protected String[] getValidateOriginalRealDealHistoryExistError() {
        // 呼ばれない、実装不要
        throw new FatalException();
    }

    /**
     * <p>元取引任意項目チェックのエラーコード定義。</p>
     *
     * <pre>
     * String[0] カード番号(暗号化)と一致しない場合
     * String[1] 取引金額と一致しない場合
     * String[2] 有効期限と一致しない場合
     * String[3] 支払区分と一致しない場合
     * String[4] 元承認番号と一致しない場合
     * </pre>
     *
     * @return エラーコード配列
     */
    protected String[] getValidateOptionalItemError() {
        // 呼ばれない、実装不要
        throw new FatalException();
    }

    /**
     * <p>元取引情報（対面取引履歴）の状態チェックのエラーコード定義。</p>
     *
     * <pre>
     * String[0] 《対面取引履歴》.操作種別が想定外の場合
     * String[1] 元取引の結果コード=”正常値”以外、あるいは取引結果状態=”成功”以外の場合
     * String[2] 元取引の要求取消フラグ=「取消済み」の場合
     * </pre>
     *
     * @return エラーコード配列
     */
    protected String[] getValidateOriginalRealDealHistoryStateError() {
        // 呼ばれない、実装不要
        throw new FatalException();
    }

    /**
     * <p>元取引情報（対面取引）の状態チェックのエラーコード定義。</p>
     *
     * <pre>
     * String[0] 対面取引のロックフラグが「ロック中」である場合
     * String[1] 元取引の《対面取引履歴》. 対面取引履歴UID≠《対面取引》.最終成功操作・対面取引履歴UIDの場合
     * String[2] 《対面取引》.最終成功アドバイス_対面取引履歴UID が null でない場合
     * </pre>
     *
     * @return エラーコード配列
     */
    protected String[] getValidateOriginalRealDealStateError() {
        // 呼ばれない、実装不要
        throw new FatalException();
    }

    /**
     * <p>
     * Capsリクエストの作成(オーソリ（IC認証要求）、オーソリ売上)。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param cardMedia ICカード取引チェック
     * @return capsRequestAuthory オーソリのリクエスト
     * @throws PaymentException Exception
     */
    protected CapsRequestAuthory createCapsRequestAuthoryForAuth(
        PaymentRequest paymentRequest, int cardMedia) throws PaymentException {
        CapsRequestAuthory capsRequestAuthory = new CapsRequestAuthory();

        // 宛先センターＩＤ
        capsRequestAuthory.setCenterCode(getCenterCode());

        // 被仕向会社コード {カード会社.加盟店契約会社コード}
        CreditCardCoEntity creditCardCoEntity =
            getCreditCardCoEntityInfo(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN),
                getTerminalEntity().getTerminalId(), false,
                paymentRequest.getValue(PaymentRequest.Keys.Credit.KID));

        capsRequestAuthory.setIndcCompCode(creditCardCoEntity.getMemberStoreCoCd());

        // 仕向区分
        capsRequestAuthory.setDestType(CapsRequestBase.CENTER_DEAL_DEST_AGENT);

        // 会員番号
        capsRequestAuthory.setCardNo(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN));

        // プロセシングコード
        capsRequestAuthory.setProcessingCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.PROCESSINGCODE));

        // 取引金額
        capsRequestAuthory.setAmount(paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT));

        // システムトレースオーディットナンバ
        String sta =
            String.valueOf(SequenceAccessorUtils.getLongNextSequence(getTenantSession(),
                Sequence.SEQ_STA));
        capsRequestAuthory.setSta(sta);

        // 現地取引日時
        String localDealDate =
            DateUtility.formatYYMMDDHHMMSS(DateUtility.convertYYYYMMDDHHMMSSToDate(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE)));
        capsRequestAuthory.setLocalTrdDate(localDealDate);

        // 有効期限
        // [メモ] 後続処理（callCapsAuthory）にて、JIS1情報またはJIS2情報が入力されている場合にクリアしており、ここでは問答無用にセットしている。
        capsRequestAuthory.setExpirationDate(paymentRequest.getValue(PaymentRequest.Keys.Credit.EXPIRATIONDATE));

        // 商品コード
        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS))) {
            capsRequestAuthory.setCmdtCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS));
        } else {
            // ｛クレジット端末.デフォルト商品コード｝
            capsRequestAuthory.setCmdtCode(creditTerminalEntity.getDefaultItemCd());
        }

        // POSデータコード
        capsRequestAuthory.setPosDataCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.POSDATACODE));

        // ファンクションコード
        capsRequestAuthory.setFunctionCode(CapsRequestAuthory.FUNCTIONCODE_MSCREDIT_AUTHORY);

        // メッセージ理由コード
        capsRequestAuthory.setMsgReasonCode(CapsRequestBase.MSG_REASON_CODE_DEFAULT);

        // 加盟店業種コード  {店舗.加盟店業種コード}
        capsRequestAuthory.setMbrStoreTypeCode(storeEntity.getMemberStoreCategoryCd());

        // オリジナル金額
        capsRequestAuthory.setOriginalAmount(paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT));

        // 加盟店会社コード  {店舗.加盟店会社コード}
        capsRequestAuthory.setMbrStoreCompCode(storeEntity.getMemberStoreCompanyCd());

        // JIS1情報
        if (cardMedia == CardMedia.IC.getCode()) {
            capsRequestAuthory.setjIS1Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS1INFO));
        }

        // 加盟店端末番号  {クレジット端末.事業会社端末ID}
        capsRequestAuthory.setMbrStoreTermNo(creditTerminalEntity.getCompanyTerminalId());

        // 加盟店番号
        String mbrStoreNo = getMbrStoreNo(
            capsRequestAuthory.getIndcCompCode(),
            paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN),
            paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE),
            getTerminalEntity().getTerminalId(),
            false,
            paymentRequest.getValue(PaymentRequest.Keys.Credit.KID),
            creditCardCoEntity);
        capsRequestAuthory.setMbrStoreNo(mbrStoreNo);

        // JIS2情報
        if (cardMedia == CardMedia.IC.getCode()) {
            capsRequestAuthory.setjIS2Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS2INFO));
        }

        // 取引通貨コード
        capsRequestAuthory.setTrdCurrencyCode(CapsRequestBase.TRDCURRENCYCODE_JPY);

        // 入力暗証番号
        capsRequestAuthory.setPassword(paymentRequest.getValue(PaymentRequest.Keys.Credit.PASSWORD));

        // ICカード関連データ長
        // ICカード関連データ
        if (cardMedia == CardMedia.IC.getCode()) {
            capsRequestAuthory.setiCCardDataSize(paymentRequest.getValue(PaymentRequest.Keys.Credit.ICCARDDATASIZE));
            capsRequestAuthory.setiCCardData(paymentRequest.getValue(PaymentRequest.Keys.Credit.ICCARDDATA));
        }

        // 国内使用予約域
        String strCapsPrmLocalUsedResrvArea =
            createCapsRequestPrmLocalUsedResrvAreaForAuth(paymentRequest,
                creditTerminalEntity.getCompanyTerminalId());
        capsRequestAuthory.setLocalUsedResrvArea(strCapsPrmLocalUsedResrvArea);

        // 個社使用予約域
        String comUsedResrvArea = StringUtils.leftPad("", 121);
        capsRequestAuthory.setComUsedResrvArea(comUsedResrvArea);

        // カードネット拡張使用域
        String strCapsPrmJcnExpResrvArea =
            createCapsRequestPrmJcnExpResrvAreaForAuth(paymentRequest.getValue(PaymentRequest.Keys.Credit.CV));
        capsRequestAuthory.setJcnExpResrvArea(strCapsPrmJcnExpResrvArea);

        return capsRequestAuthory;
    }

    /**
     * <p>
     * Capsリクエストの作成(オーソリアドバイス（取引承認）)。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param originalRealDealHistoryEntity 元取引履歴情報
     * @return オーソリアドバイスのリクエスト
     * @throws PaymentException Exception
     */
    protected CapsRequestAuthoryAdvice createCapsRequestAuthoryAdvice(
        PaymentRequest paymentRequest,
        RealDealHistoryEntity originalRealDealHistoryEntity) throws PaymentException {

        CapsRequestAuthoryAdvice capsRequest = new CapsRequestAuthoryAdvice();

        // 宛先センターＩＤ
        capsRequest.setCenterCode(getCenterCode());

        // 被仕向会社コード(元取引履歴)
        capsRequest.setIndcCompCode(originalRealDealHistoryEntity.getDstCoCdMemStoreCoCd());

        // 仕向区分
        capsRequest.setDestType(CapsRequestBase.CENTER_DEAL_DEST_AGENT);

        // 会員番号(元取引履歴)
        capsRequest.setCardNo(decryptPan(originalRealDealHistoryEntity.getCardNoEncryption()));

        // プロセシングコード
        capsRequest.setProcessingCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.PROCESSINGCODE));

        // 取引金額(元取引履歴)
        capsRequest.setAmount(String.valueOf(originalRealDealHistoryEntity.getDealAmountResponse()));

        // システムトレースオーディットナンバ
        String sta =
            String.valueOf(SequenceAccessorUtils.getLongNextSequence(getTenantSession(),
                Sequence.SEQ_STA));
        capsRequest.setSta(sta);

        // 現地取引日時
        String localDealDate =
            DateUtility.formatYYMMDDHHMMSS(DateUtility.convertYYYYMMDDHHMMSSToDate(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE)));
        capsRequest.setLocalTrdDate(localDealDate);

        // 商品コード
        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS))) {
            capsRequest.setCmdtCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS));
        } else {
            // (元取引履歴)
            capsRequest.setCmdtCode(originalRealDealHistoryEntity.getItemCd());
        }

        // POSデータコード
        capsRequest.setPosDataCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.POSDATACODE));

        // ファンクションコード
        capsRequest.setFunctionCode(
            CapsRequestAuthoryAdvice.FUNCTIONCODE_MSCREDIT_AUTHORY_ADVICE);

        // メッセージ理由コード
        capsRequest.setMsgReasonCode(CapsRequestBase.MSG_REASON_CODE_DEFAULT);

        // 加盟店業種コード(元取引履歴)
        capsRequest.setMbrStoreTypeCode(originalRealDealHistoryEntity.getMemberStoreCategoryCd());

        // 精査日
        capsRequest.setScrtDate(originalRealDealHistoryEntity.getCheckDay());

        // オリジナル金額(元取引履歴)
        capsRequest.setOriginalAmount(String.valueOf(originalRealDealHistoryEntity.getDealAmountResponse()));

        // 加盟店会社コード(元取引履歴)
        capsRequest.setMbrStoreCompCode(originalRealDealHistoryEntity.getMemberStoreCompanyCd());

        // JIS1情報
        capsRequest.setjIS1Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS1INFO));

        // リトリーバルリファレンスナンバ
        capsRequest.setRtRefNo(originalRealDealHistoryEntity.getRetrievalRefNumber());

        // 承認コード
        capsRequest.setApproveCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.APPROVENO));

        // アクションコード（JCN）
        Integer actionCdJcnInt = originalRealDealHistoryEntity.getActionCdJcn();
        // 先頭0埋めした文字列をセット。（DBには数値で保存されているため）
        String actionCdJcn = StringFormatter.leftPad(
            String.valueOf(actionCdJcnInt), 3, "0");
        capsRequest.setActionCodeJcn(actionCdJcn);

        // 加盟店端末番号(元取引履歴)
        capsRequest.setMbrStoreTermNo(originalRealDealHistoryEntity.getMemberStoreTerminalNo());

        // 加盟店番号(元取引履歴)
        capsRequest.setMbrStoreNo(originalRealDealHistoryEntity.getMemberStoreNo());

        // JIS2情報
        capsRequest.setjIS2Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS2INFO));

        // 国内レスポンスコード
        capsRequest.setLocalRespCode(originalRealDealHistoryEntity.getDomesticResponseCd());

        // 取引通貨コード
        capsRequest.setTrdCurrencyCode(CapsRequestBase.TRDCURRENCYCODE_JPY);

        // ICカード関連データ長
        capsRequest.setiCCardDataSize(paymentRequest.getValue(PaymentRequest.Keys.Credit.ICCARDDATASIZE));

        // ICカード関連データ
        capsRequest.setiCCardData(paymentRequest.getValue(PaymentRequest.Keys.Credit.ICCARDDATA));

        // オーソリ判定センターID
        capsRequest.setAuthJudgeCenterID(originalRealDealHistoryEntity.getAuthoriDecisionCenterId());

        // 国内使用予約域
        String strCapsPrmLocalUsedResrvArea =
            createCapsRequestPrmLocalUsedResrvAreaForAuthoryAdvice(paymentRequest,
                originalRealDealHistoryEntity);
        capsRequest.setLocalUsedResrvArea(strCapsPrmLocalUsedResrvArea);

        // カードネット拡張使用域
        String strCapsPrmJcnExpResrvArea =
            createCapsRequestPrmJcnExpResrvAreaForAuth(paymentRequest.getValue(PaymentRequest.Keys.Credit.CV));
        capsRequest.setJcnExpResrvArea(strCapsPrmJcnExpResrvArea);

        return capsRequest;
    }

    /**
     * <p>
     * Capsリクエストの作成(オーソリアドバイス(取引拒否(1st)))。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @return オーソリアドバイスのリクエスト
     * @throws PaymentException Exception
     */
    protected CapsRequestAuthoryAdvice createCapsRequestAuthoryForAdviceDealReject1st(
        PaymentRequest paymentRequest) throws PaymentException {

        CapsRequestAuthoryAdvice capsRequest = new CapsRequestAuthoryAdvice();

        // 宛先センターＩＤ
        capsRequest.setCenterCode(getCenterCode());

        // 被仕向会社コード {カード会社.加盟店契約会社コード}
        CreditCardCoEntity creditCardCoEntity =
            getCreditCardCoEntityInfo(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN),
                getTerminalEntity().getTerminalId(), false,
                null);

        capsRequest.setIndcCompCode(creditCardCoEntity.getMemberStoreCoCd());

        // 仕向区分
        capsRequest.setDestType(CapsRequestBase.CENTER_DEAL_DEST_AGENT);

        // 会員番号(元取引履歴)
        capsRequest.setCardNo(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN));

        // プロセシングコード
        capsRequest.setProcessingCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.PROCESSINGCODE));

        // 取引金額
        capsRequest.setAmount(paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT));

        // システムトレースオーディットナンバ
        String sta =
            String.valueOf(SequenceAccessorUtils.getLongNextSequence(getTenantSession(),
                Sequence.SEQ_STA));
        capsRequest.setSta(sta);

        // 現地取引日時
        String localDealDate =
            DateUtility.formatYYMMDDHHMMSS(DateUtility.convertYYYYMMDDHHMMSSToDate(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE)));
        capsRequest.setLocalTrdDate(localDealDate);

        // 商品コード
        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS))) {
            capsRequest.setCmdtCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS));
        } else {
            capsRequest.setCmdtCode(creditTerminalEntity.getDefaultItemCd());
        }

        // POSデータコード
        capsRequest.setPosDataCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.POSDATACODE));

        // ファンクションコード
        capsRequest.setFunctionCode(
            CapsRequestAuthoryAdvice.FUNCTIONCODE_MSCREDIT_AUTHORY_ADVICE);

        // メッセージ理由コード
        capsRequest.setMsgReasonCode(CapsRequestBase.MSG_REASON_CODE_DEFAULT);

        // 加盟店業種コード
        capsRequest.setMbrStoreTypeCode(storeEntity.getMemberStoreCategoryCd());

        // 精査日
        // GW受付日時を設定する。
        capsRequest.setScrtDate(DateUtility.getCurrentDateYYMMDD());

        // オリジナル金額
        capsRequest.setOriginalAmount(paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT));

        // 加盟店会社コード  {店舗.加盟店会社コード}
        capsRequest.setMbrStoreCompCode(storeEntity.getMemberStoreCompanyCd());

        // JIS1情報
        capsRequest.setjIS1Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS1INFO));

        // リトリーバルリファレンスナンバ
        // TODO:cC23281 #161　仕様問合せ中。（オーソリアドバイス(取引拒否(1st))の場合、元取引の情報がない。）
        // 『ここの設定値は相談したいです。
        // 　12桁なので一旦端末処理通番をいれておくか新たにシーケンスを創設するか』とのこと。
        // →とりあえず、12桁まで0埋めした端末処理通番を設定しておく。
        capsRequest.setRtRefNo(StringFormatter.leftPad(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMPROCNO), 12, "0"));

        // 承認コード
        if (PaymentValidators.NOT_EMPTY.validate(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.APPROVENO))) {
            capsRequest.setApproveCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.APPROVENO));
        } else {
            capsRequest.setApproveCode("000000");
        }

        // アクションコード（JCN）
        capsRequest.setActionCodeJcn(paymentRequest.getValue(PaymentRequest.Keys.Credit.ACTIONCD));

        // 加盟店端末番号  {クレジット端末.事業会社端末ID}
        capsRequest.setMbrStoreTermNo(creditTerminalEntity.getCompanyTerminalId());

        // 加盟店番号
        String mbrStoreNo = getMbrStoreNo(
            capsRequest.getIndcCompCode(),
            paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN),
            paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE),
            getTerminalEntity().getTerminalId(),
            false,
            null,
            null);
        capsRequest.setMbrStoreNo(mbrStoreNo);

        // JIS2情報
        capsRequest.setjIS2Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS2INFO));

        // 国内レスポンスコード
        capsRequest.setLocalRespCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.DOMESTICRESPONSECD));

        // 取引通貨コード
        capsRequest.setTrdCurrencyCode(CapsRequestBase.TRDCURRENCYCODE_JPY);

        // ICカード関連データ長
        capsRequest.setiCCardDataSize(paymentRequest.getValue(PaymentRequest.Keys.Credit.ICCARDDATASIZE));

        // ICカード関連データ
        capsRequest.setiCCardData(paymentRequest.getValue(PaymentRequest.Keys.Credit.ICCARDDATA));

        // オーソリ判定センターID
        // ALL"スペース"

        // 国内使用予約域
        String strCapsPrmLocalUsedResrvArea =
            createCapsRequestPrmLocalUsedResrvAreaForAuth(paymentRequest,
                creditTerminalEntity.getCompanyTerminalId());
        capsRequest.setLocalUsedResrvArea(strCapsPrmLocalUsedResrvArea);

        // カードネット拡張使用域
        String strCapsPrmJcnExpResrvArea =
            createCapsRequestPrmJcnExpResrvAreaForAuth(paymentRequest.getValue(PaymentRequest.Keys.Credit.CV));
        capsRequest.setJcnExpResrvArea(strCapsPrmJcnExpResrvArea);

        return capsRequest;
    }

    /**
     * <p>
     * Capsリクエストの作成(オーソリアドバイス(取引拒否(2nd)))。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param originalRealDealHistoryEntity 元取引履歴情報
     * @return オーソリアドバイスのリクエスト
     * @throws PaymentException Exception
     */
    protected CapsRequestAuthoryAdvice createCapsRequestAuthoryForAdviceDealReject2nd(
        PaymentRequest paymentRequest,
        RealDealHistoryEntity originalRealDealHistoryEntity) throws PaymentException {

        CapsRequestAuthoryAdvice capsRequest = new CapsRequestAuthoryAdvice();

        // 宛先センターＩＤ
        capsRequest.setCenterCode(getCenterCode());

        // 被仕向会社コード(元取引履歴)
        capsRequest.setIndcCompCode(originalRealDealHistoryEntity.getDstCoCdMemStoreCoCd());

        // 仕向区分
        capsRequest.setDestType(CapsRequestBase.CENTER_DEAL_DEST_AGENT);

        // 会員番号(元取引履歴)
        capsRequest.setCardNo(decryptPan(originalRealDealHistoryEntity.getCardNoEncryption()));

        // プロセシングコード
        capsRequest.setProcessingCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.PROCESSINGCODE));

        // 取引金額(元取引履歴)
        capsRequest.setAmount(String.valueOf(originalRealDealHistoryEntity.getDealAmountResponse()));

        // システムトレースオーディットナンバ
        String sta =
            String.valueOf(SequenceAccessorUtils.getLongNextSequence(getTenantSession(),
                Sequence.SEQ_STA));
        capsRequest.setSta(sta);

        // 現地取引日時
        String localDealDate =
            DateUtility.formatYYMMDDHHMMSS(DateUtility.convertYYYYMMDDHHMMSSToDate(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE)));
        capsRequest.setLocalTrdDate(localDealDate);

        // 商品コード
        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS))) {
            capsRequest.setCmdtCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS));
        } else {
            // (元取引履歴)
            capsRequest.setCmdtCode(originalRealDealHistoryEntity.getItemCd());
        }

        // POSデータコード
        capsRequest.setPosDataCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.POSDATACODE));

        // ファンクションコード
        capsRequest.setFunctionCode(
            CapsRequestAuthoryAdvice.FUNCTIONCODE_MSCREDIT_AUTHORY_ADVICE);

        // メッセージ理由コード
        capsRequest.setMsgReasonCode(CapsRequestBase.MSG_REASON_CODE_DEFAULT);

        // 加盟店業種コード(元取引履歴)
        capsRequest.setMbrStoreTypeCode(originalRealDealHistoryEntity.getMemberStoreCategoryCd());

        // 精査日
        capsRequest.setScrtDate(originalRealDealHistoryEntity.getCheckDay());

        // オリジナル金額(元取引履歴)
        capsRequest.setOriginalAmount(String.valueOf(originalRealDealHistoryEntity.getDealAmountResponse()));

        // 加盟店会社コード(元取引履歴)
        capsRequest.setMbrStoreCompCode(originalRealDealHistoryEntity.getMemberStoreCompanyCd());

        // JIS1情報
        capsRequest.setjIS1Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS1INFO));

        // リトリーバルリファレンスナンバ
        capsRequest.setRtRefNo(originalRealDealHistoryEntity.getRetrievalRefNumber());

        // 承認コード
        if (PaymentValidators.NOT_EMPTY.validate(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.APPROVENO))) {
            capsRequest.setApproveCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.APPROVENO));
        } else {
            capsRequest.setApproveCode("000000");
        }

        // アクションコード（JCN）
        Integer actionCdJcnInt = originalRealDealHistoryEntity.getActionCdJcn();
        // 先頭0埋めした文字列をセット。（DBには数値で保存されているため）
        String actionCdJcn = StringFormatter.leftPad(
            String.valueOf(actionCdJcnInt), 3, "0");
        capsRequest.setActionCodeJcn(actionCdJcn);

        // 加盟店端末番号(元取引履歴)
        capsRequest.setMbrStoreTermNo(originalRealDealHistoryEntity.getMemberStoreTerminalNo());

        // 加盟店番号(元取引履歴)
        capsRequest.setMbrStoreNo(originalRealDealHistoryEntity.getMemberStoreNo());

        // JIS2情報
        capsRequest.setjIS2Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS2INFO));

        // 国内レスポンスコード
        capsRequest.setLocalRespCode(originalRealDealHistoryEntity.getDomesticResponseCd());

        // 取引通貨コード
        capsRequest.setTrdCurrencyCode(CapsRequestBase.TRDCURRENCYCODE_JPY);

        // ICカード関連データ長
        capsRequest.setiCCardDataSize(paymentRequest.getValue(PaymentRequest.Keys.Credit.ICCARDDATASIZE));

        // ICカード関連データ
        capsRequest.setiCCardData(paymentRequest.getValue(PaymentRequest.Keys.Credit.ICCARDDATA));

        // オーソリ判定センターID
        capsRequest.setAuthJudgeCenterID(originalRealDealHistoryEntity.getAuthoriDecisionCenterId());

        // 国内使用予約域
        String strCapsPrmLocalUsedResrvArea =
            createCapsRequestPrmLocalUsedResrvAreaForAuthoryAdvice(paymentRequest,
                originalRealDealHistoryEntity);
        capsRequest.setLocalUsedResrvArea(strCapsPrmLocalUsedResrvArea);

        // カードネット拡張使用域
        String strCapsPrmJcnExpResrvArea =
            createCapsRequestPrmJcnExpResrvAreaForAuth(paymentRequest.getValue(PaymentRequest.Keys.Credit.CV));
        capsRequest.setJcnExpResrvArea(strCapsPrmJcnExpResrvArea);

        return capsRequest;
    }

    /**
     * <p>
     * Capsリクエストの作成(売上取消)。
     * </p>
     *
     * @author cC20041
     *
     * @param paymentRequest 決済共通リクエスト
     * @param realDealHistoryEntity 元取引履歴情報Entity
     * @param terminalSerialNo 元々取引履歴情報の端末処理通番
     * @param cardMedia ICカード取引チェック
     * @return capsRequestAuthory オーソリのリクエスト
     * @throws PaymentException Exception
     */
    protected CapsRequestAuthory createCapsRequestAuthoryForCancel(PaymentRequest paymentRequest,
        RealDealHistoryEntity realDealHistoryEntity,
        String terminalSerialNo,
        int cardMedia) throws PaymentException {

        CapsRequestAuthory capsRequestAuthory = new CapsRequestAuthory();

        // 宛先センターＩＤ
        capsRequestAuthory.setCenterCode(getCenterCode());

        // 被仕向会社コード(元取引履歴)
        capsRequestAuthory.setIndcCompCode(realDealHistoryEntity.getDstCoCdMemStoreCoCd());

        // 仕向区分
        capsRequestAuthory.setDestType(CapsRequestBase.CENTER_DEAL_DEST_AGENT);

        // 会員番号(元取引履歴)
        capsRequestAuthory.setCardNo(decryptPan(realDealHistoryEntity.getCardNoEncryption()));

        // プロセシングコード
        capsRequestAuthory.setProcessingCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.PROCESSINGCODE));

        // 取引金額
        capsRequestAuthory.setAmount(String.valueOf(realDealHistoryEntity.getDealAmountResponse()));

        // システムトレースオーディットナンバ
        String sta =
            String.valueOf(SequenceAccessorUtils.getLongNextSequence(getTenantSession(),
                Sequence.SEQ_STA));
        capsRequestAuthory.setSta(sta);

        // 現地取引日時
        String localDealDate =
            DateUtility.formatYYMMDDHHMMSS(DateUtility.convertYYYYMMDDHHMMSSToDate(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE)));
        capsRequestAuthory.setLocalTrdDate(localDealDate);

        // 有効期限(元取引履歴)
        capsRequestAuthory.setExpirationDate(String.valueOf(realDealHistoryEntity.getExpirationDate()));

        // 商品コード(元取引履歴)
        capsRequestAuthory.setCmdtCode(realDealHistoryEntity.getItemCd());

        // POSデータコード
        capsRequestAuthory.setPosDataCode(paymentRequest.getValue(PaymentRequest.Keys.Credit.POSDATACODE));

        // ファンクションコード
        capsRequestAuthory.setFunctionCode(CapsRequestAuthory.FUNCTIONCODE_MSCREDIT_AUTHORY_CANCEL);

        // メッセージ理由コード
        capsRequestAuthory.setMsgReasonCode(CapsRequestBase.MSG_REASON_CODE_DEFAULT);

        // 加盟店業種コード(元取引履歴)
        capsRequestAuthory.setMbrStoreTypeCode(realDealHistoryEntity.getMemberStoreCategoryCd());

        // オリジナル金額
        capsRequestAuthory.setOriginalAmount(String.valueOf(realDealHistoryEntity.getDealAmountResponse()));

        // 加盟店会社コード(元取引履歴)
        capsRequestAuthory.setMbrStoreCompCode(realDealHistoryEntity.getMemberStoreCompanyCd());

        // JIS1情報
        capsRequestAuthory.setjIS1Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS1INFO));

        // 加盟店端末番号(元取引履歴)
        capsRequestAuthory.setMbrStoreTermNo(realDealHistoryEntity.getMemberStoreTerminalNo());

        // 加盟店番号(元取引履歴)
        capsRequestAuthory.setMbrStoreNo(realDealHistoryEntity.getMemberStoreNo());

        // JIS2情報
        capsRequestAuthory.setjIS2Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS2INFO));

        // 取引通貨コード
        capsRequestAuthory.setTrdCurrencyCode(CapsRequestBase.TRDCURRENCYCODE_JPY);

        // 入力暗証番号
        capsRequestAuthory.setPassword(paymentRequest.getValue(PaymentRequest.Keys.Credit.PASSWORD));

        // ICカード関連データ長とICカード関連データ
        if (cardMedia == CardMedia.IC.getCode()) {
            capsRequestAuthory.setiCCardDataSize(paymentRequest.getValue(PaymentRequest.Keys.Credit.ICCARDDATASIZE));
            capsRequestAuthory.setiCCardData(paymentRequest.getValue(PaymentRequest.Keys.Credit.ICCARDDATA));
        }

        // 国内使用予約域
        String strCapsPrmLocalUsedResrvArea =
            createCapsRequestPrmLocalUsedResrvAreaForCancel(paymentRequest,
                realDealHistoryEntity,
                terminalSerialNo);
        capsRequestAuthory.setLocalUsedResrvArea(strCapsPrmLocalUsedResrvArea);

        return capsRequestAuthory;

        // 以下の項目はALLスペースのため、設定しない。
        // 個社使用予約域
        // カードネット拡張使用域
    }

    /**
     * <p>
     * Capsリクエスト情報－国内使用予約域の作成(オーソリ売上、銀聯売上)。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param companyTerminalId 端末識別番号
     * @return 国内使用予約域
     */
    protected String createCapsRequestPrmLocalUsedResrvAreaForAuth(PaymentRequest paymentRequest,
        String companyTerminalId) {
        // 戻り値
        StringBuilder sb = new StringBuilder();

        // 税・その他
        String taxOthers =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TAXOTHERS);
        // 支払区分
        Integer payMode = Integer.parseInt(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE));
        // 分割回数
        String installmentsTimes = paymentRequest.getValue(PaymentRequest.Keys.Credit.INSTALLMENTSTIMES);
        // 支払開始月
        String payStartMonth = paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYSTARTMONTH);
        // 支払方法
        String paymentType = getPaymentTypeMethod(payMode, installmentsTimes, payStartMonth);

        // 端末識別番号 + 端末処理通番 + 支払区分 + 税・その他 + 取消／返品区分 + 承認番号 + 伝票番号 + 支払方法
        sb.append(getDNPCenterCode() + companyTerminalId);
        sb.append(paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMPROCNO));
        sb.append(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE));

        if (StringUtils.isEmpty(taxOthers)) {
            sb.append("0000000");
        } else {
            sb.append(taxOthers);
        }
        sb.append(StringUtils.leftPad(StringUtils.EMPTY, 1));
        sb.append(StringUtils.leftPad(StringUtils.EMPTY, 6));
        sb.append(StringUtils.leftPad(StringUtils.EMPTY, 5));
        sb.append(paymentType);

        return sb.toString();
    }

    /**
     * <p>
     * オーソリアドバイスCapsリクエスト情報の国内使用予約域の設定。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param realHistoryEntity 元取引履歴情報
     * @return 国内使用予約域
     */
    protected String createCapsRequestPrmLocalUsedResrvAreaForAuthoryAdvice(PaymentRequest paymentRequest,
        RealDealHistoryEntity realHistoryEntity) {

        // 戻り値
        StringBuilder sb = new StringBuilder();

        // 支払区分(元取引履歴)
        Integer payMode = realHistoryEntity.getCreditPaymentTypeUid();
        // 分割回数(元取引履歴)
        Integer installmentsTimes = realHistoryEntity.getDomesticPayInstallmentCnt();
        // 支払開始月(元取引履歴)
        Integer payStartMonth = realHistoryEntity.getDomesticPayStartMonth();
        // 支払方法
        String paymentType = getPaymentTypeMethod(payMode,
            String.valueOf(installmentsTimes), String.valueOf(payStartMonth));

        // 端末識別番号
        ApplicationProperty appProperty = ApplicationConfig.getApplicationProperty();
        sb.append(appProperty.getStringValue(ApplicationProperty.PSSGW_CORE_CAPS_PARAM_FROM_CENTER_CODE));
        sb.append(realHistoryEntity.getMemberStoreTerminalNo());

        // 端末処理通番
        sb.append(paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMPROCNO));

        // 支払区分
        sb.append(String.valueOf(payMode));

        // 税・その他(元取引履歴)
        String domesticTaxOther = paymentRequest.getValue(PaymentRequest.Keys.Credit.TAXOTHERS);
        if (StringUtils.isEmpty(domesticTaxOther)) {
            sb.append("0000000");
        } else {
            sb.append(domesticTaxOther);
        }

        // 取消／返品区分
        sb.append(StringUtils.leftPad(StringUtils.EMPTY, 1));

        // 承認番号
        sb.append(StringUtils.leftPad(StringUtils.EMPTY, 6));

        // 伝票番号
        sb.append(StringUtils.leftPad(StringUtils.EMPTY, 5));

        // 支払方法
        sb.append(paymentType);

        return sb.toString();
    }

    /**
     * <p>
     * 障害取消アドバイスCapsリクエスト情報の国内使用予約域の設定。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param realHistoryEntity 元取引履歴情報
     * @return 国内使用予約域
     */
    protected String createCapsRequestPrmLocalUsedResrvArea(PaymentRequest paymentRequest,
        RealDealHistoryEntity realHistoryEntity) {

        // 操作種別
        Integer operateTypeUid = realHistoryEntity.getOperateTypeUid();

        // 取消／返品区分、伝票番号、支払方法の編集
        String cancelReturnType = null;
        String slipNo = null;
        StringBuilder paymentMethod = new StringBuilder();
        // 元取引が「売上」、「オーソリ予約」、「売上（ギャザリング）」、「オーソリ(IC認証要求)」の場合
        // または、元取引が「売上取消」、「取消（ギャザリング）」の場合
        if (OperateType.CREDIT_CAPTURE.getUid() == operateTypeUid
            || OperateType.CREDIT_AUTHORI_IC_AUTH_REQUEST.getUid() == operateTypeUid
            || OperateType.CREDIT_AUTHORY_RESERVATION.getUid() == operateTypeUid
            || OperateType.CREDIT_GATHERING.getUid() == operateTypeUid) {
            cancelReturnType = StringUtils.SPACE;
            slipNo = StringUtils.leftPad(StringUtils.EMPTY , 5);

            // 支払区分の設定
            int payModeValue =
                realHistoryEntity.getCreditPaymentTypeUid();
            // 一括、ボーナス一括、リボ払い
            if (payModeValue == CreditPaymentType.LUMP.getUid()
                || payModeValue == CreditPaymentType.BONUS_LUMP.getUid()
                || payModeValue == CreditPaymentType.REVOLVING.getUid()) {

                paymentMethod.append("@");
                paymentMethod.append(StringUtils.LF);
                paymentMethod.append(StringUtils.leftPad(StringUtils.EMPTY, 80));

                // ボーナス併用、分割
            } else if (payModeValue == CreditPaymentType.BONUS_COMB.getUid()
                || payModeValue == CreditPaymentType.INSTALLMENT.getUid()) {

                String installmentsTimes =
                    String.valueOf(realHistoryEntity.getDomesticPayInstallmentCnt());
                installmentsTimes = StringUtils.leftPad(installmentsTimes, 2, '0');
                String month =
                    String.valueOf(realHistoryEntity.getDomesticPayStartMonth());
                month = StringUtils.leftPad(month, 2, '0');
                paymentMethod.append("A");
                paymentMethod.append(month);
                paymentMethod.append("C");
                paymentMethod.append(installmentsTimes);
                paymentMethod.append("@");
                paymentMethod.append(StringUtils.LF);
                paymentMethod.append(StringUtils.leftPad(StringUtils.EMPTY, 74));

            }

        } else if (OperateType.CREDIT_CAPTURE_CANCEL.getUid() == operateTypeUid
            || OperateType.CREDIT_AUTHORY_RESERVATION_CANCEL.getUid() == operateTypeUid
            || OperateType.CREDIT_APPROVAL_CAPTURE_CANCEL.getUid() == operateTypeUid
            || OperateType.CREDIT_GATHERING_CANCEL.getUid() == operateTypeUid) {

            cancelReturnType = CapsRequestAuthory.CANCEL_RETURN_CODE_CANCEL;
            slipNo = realHistoryEntity.getTerminalSerialNo();
            paymentMethod.append(StringUtils.rightPad(StringUtils.LF, 82));

        } else {
            throw new AssertionException();
        }

        // 戻り値
        StringBuilder sb = new StringBuilder();

        // 端末識別番号
        ApplicationProperty appProperty = ApplicationConfig.getApplicationProperty();
        sb.append(appProperty.getStringValue(ApplicationProperty.PSSGW_CORE_CAPS_PARAM_FROM_CENTER_CODE));
        sb.append(realHistoryEntity.getMemberStoreTerminalNo());

        // 端末処理通番
        sb.append(realHistoryEntity.getTerminalSerialNo());

        // 支払区分
        sb.append(realHistoryEntity.getCreditPaymentTypeUid());

        // 税・その他
        String domesticTaxOther = realHistoryEntity.getDomesticTaxOther();
        if (StringUtils.isEmpty(domesticTaxOther)) {
            sb.append("0000000");
        } else {
            sb.append(domesticTaxOther);
        }

        // 取消／返品区分
        sb.append(cancelReturnType);

        // 承認番号
        sb.append(StringUtils.leftPad(StringUtils.EMPTY, 6));

        // 伝票番号
        sb.append(slipNo);

        // 支払方法
        sb.append(paymentMethod.toString());

        return sb.toString();
    }


    /**
     * <p>
     * 支払方法を取得。
     * </p>
     *
     * @author cC20040
     *
     * @param payMode 支払区分
     * @param installmentsTimes 分割回数
     * @param payStartMonth 支払開始月
     * @return 支払方法
     */
    protected String getPaymentTypeMethod(Integer payMode,
        String installmentsTimes,
        String payStartMonth) {

        StringBuilder sb = new StringBuilder();

        Integer lump = CreditPaymentType.LUMP.getUid();
        Integer bonusLump = CreditPaymentType.BONUS_LUMP.getUid();
        Integer revolving = CreditPaymentType.REVOLVING.getUid();
        Integer bonusComb = CreditPaymentType.BONUS_COMB.getUid();
        Integer installMent = CreditPaymentType.INSTALLMENT.getUid();

        // 一括、ボーナス一括、リボ払い
        if (Integer.compare(lump, payMode) == 0 || Integer.compare(bonusLump,
            payMode) == 0 || Integer.compare(revolving, payMode) == 0) {

            sb.append("@");
            sb.append(StringUtils.LF);
            sb.append(StringUtils.repeat(StringUtils.SPACE, 80));

            // ボーナス併用、分割
        } else if (Integer.compare(bonusComb, payMode) == 0 || Integer.compare(installMent,
            payMode) == 0) {

            String installmentsTimesF = String.format("%2s", installmentsTimes)
                .replace(' ', '0');

            // 支払方法が、ボーナス併用、分割　で、支払開始月が空の場合、"00"を設定する。
            String payStartMonthTmp = payStartMonth;
            if (payStartMonthTmp.isEmpty()) {
                payStartMonthTmp = "00";
            }

            sb.append("A");
            sb.append(payStartMonthTmp);
            sb.append("C");
            sb.append(installmentsTimesF);
            sb.append("@");
            sb.append(StringUtils.LF);
            sb.append(StringUtils.repeat(StringUtils.SPACE, 74));

        }
        return sb.toString();
    }

    /**
     * Capsリクエスト情報－国内使用予約域の作成(取消系)。
     *
     * @param paymentRequest 決済共通リクエスト
     * @param realDealHistoryEntity 元取引情報
     * @param terminalSerialNo 元々取引履歴情報の端末処理通番
     * @return str 国内使用予約域
     */
    protected String createCapsRequestPrmLocalUsedResrvAreaForCancel(PaymentRequest paymentRequest,
        RealDealHistoryEntity realDealHistoryEntity,
        String terminalSerialNo) {

        // 国内使用予約域-伝票番号
        String paymentNo = null;

        // 操作種別
        String operationTypeCode =
            paymentRequest.getValue(PaymentRequest.Keys.Common.OPERATIONTYPE);
        OperateType operationType = OperateType.fromCode(PaymentType.CREDIT,
            operationTypeCode);

        // 伝票番号
        if (OperateType.CREDIT_APPROVAL_CAPTURE_CANCEL == operationType) {
            // 承認後売上取消の場合は元々取引情報(オーソリ予約)の{対面取引履歴.端末処理通番}を設定する。
            paymentNo = terminalSerialNo;
        } else {
            // 以外の場合は決済共通リクエストの<伝票番号>を設定する。
            paymentNo =
                paymentRequest.getValue(PaymentRequest.Keys.Credit.SALENUM);
        }

        // 税・その他
        String taxOther = realDealHistoryEntity.getDomesticTaxOther();
        if (StringUtils.isEmpty(taxOther)) {
            taxOther = "0000000";
        }

        // 端末識別番号 + 端末処理通番 + 支払区分 + 税・その他 + 取消／返品区分 + 承認番号 + 伝票番号 + 支払方法
        String str =
            realDealHistoryEntity.getDomesticTerminalIdNo()
                + paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMPROCNO)
                + realDealHistoryEntity.getCreditPaymentTypeUid()
                + taxOther
                + CapsRequestAuthory.CANCEL_RETURN_CODE_RETURN
                + StringUtils.leftPad(StringUtils.EMPTY, 6)
                + paymentNo
                + StringUtils.rightPad(StringUtils.LF, 82);
        return str;
    }

    /**
     * <p>
     * Capsリクエスト情報－カードネット拡張使用域の作成(オーソリ（与信）、オーソリARQC、オーソリアドバイス、銀聯売上)。
     * </p>
     *
     * @param cv セキュリティコード
     * @return カードネット拡張使用域
     */
    protected String createCapsRequestPrmJcnExpResrvAreaForAuth(String cv) {

        // 戻り値
        String editCardNetArea = null;

        if (PaymentValidators.NOT_EMPTY.validate(cv)) {
            StringBuilder sb = new StringBuilder();
            sb.append("012");
            sb.append("A01006");
            sb.append("11");
            sb.append(StringUtils.leftPad(cv, 4, "0"));
            editCardNetArea = StringUtils.rightPad(sb.toString(), 184);
        }

        return editCardNetArea;
    }

    /**
     * <p>
     * 端末情報の有効性チェック。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    protected void checkTerminalInfo(PaymentRequest paymentRequest) throws PaymentException {

        String terminalId =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMINALID);
        CreditTerminalDao creditTerminalDao =
            new CreditTerminalDao(getCommonSession());

        logger.info("checkTerminalInfo: terminalId=" + terminalId);

        List<Object[]> list =
            creditTerminalDao.findCreditTerminalByTerminalId(terminalId);

        if (list == null || list.size() != 1) {
            logger.info("クレジット端末情報の取得に失敗 : terminalId=" + terminalId);
            throw new PaymentException(getCheckTerminalInfoErrorCode());
        }

        CreditTerminalEntity creditTerminalEntity = (CreditTerminalEntity) list.get(0)[0];
        setCreditTerminalEntity(creditTerminalEntity);
        setTerminalEntity((TerminalEntity) list.get(0)[1]);
        setStoreEntity((StoreEntity) list.get(0)[2]);
        setDepartmentEntity((DepartmentEntity) list.get(0)[3]);
        setClientCompanyEntity((ClientCompanyEntity) list.get(0)[4]);

        Date currentDay = DateUtility.getCurrentDay();
        // 端末.利用開始日が現在日時より後の場合
        if (creditTerminalEntity.getUseStartDay() != null
            && !(creditTerminalEntity.getUseStartDay().compareTo(currentDay) <= 0)) {
            throw new PaymentException(getCheckTerminalUseStartErrorCode());
        }

        // 端末.利用終了日が設定されていて、現在日時より前の場合
        if (creditTerminalEntity.getUseEndDay() != null
            && !(0 <= creditTerminalEntity.getUseEndDay().compareTo(currentDay))) {
            throw new PaymentException(getCheckTerminalUseEndErrorCode());
        }

    }

    /**
     * <p>
     * 属性情報の問合せ。
     * </p>
     *
     * @param terminalUid 端末情報UID
     */
    protected void inquiryAttributeInfo(long terminalUid) {

        TerminalDao terminalDao = new TerminalDao(getCommonSession());
        List<Object[]> attrInfoList =
            terminalDao.findRequestHistoryColumnByTerminalUid(terminalUid);

        logger.info("inquiryAttributeInfo: terminalUid=" + terminalUid);

        if (attrInfoList == null || attrInfoList.size() != 1) {
            logger.info("属性情報の問合せに失敗 : terminalUid=" + terminalUid);
            return;
        }

        Object[] attr = attrInfoList.get(0);
        setDptSelectItemName1((String) attr[3]);
        setDptSelectItemName2((String) attr[4]);
        setStoreSelectItemName1((String) attr[5]);
        setStoreSelectItemName2((String) attr[6]);
        setTerminalSelectItemName1((String) attr[7]);
        setTerminalSelectItemName2((String) attr[8]);
    }

//    /**
//     * <p>
//     * カード媒体判定。マニュアル判定。
//     *
//     * </p>
//     *
//     * @param posDataCode POSデータコード
//     * @return true:マニュアル false:それ以外
//     */
//    protected boolean isManual(String posDataCode) {
//        if (posDataCode == null || posDataCode.length() < 1) {
//            throw new FatalException();
//        }
//
//        if ("1".equals(posDataCode.substring(0, 1))) {
//            return true;
//        }
//
//        return false;
//    }

    /**
     * <p>
     * カード媒体判定。
     * </p>
     *
     * @param posDataCode POSデータコード
     * @return MSまたはICのコード値
     */
    protected int getCardMedia(String posDataCode) {

        if (CardMedia.isMsFromPosDataCode(posDataCode)) {
            return CardMedia.MS.getCode();
        }

        if (CardMedia.isIcFromPosDataCode(posDataCode)) {
            return CardMedia.IC.getCode();
        }

        return CardMedia.NA.getCode();
    }

    /**
     * <p>
     * 対面取引（オーソリ、オーソリ取消取引）実行。
     * </p>
     * <p>※本メソッドコール前に、beginTenantTransaction()を呼び出しておくこと。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param cardMedia カード媒体
     * @param errCode エラーコード
     *            errCode[0] 同時実行超過エラー
     *            errCode[1] 接続モジュールタイムアウトエラー
     *            errCode[2] 接続モジュールエラー
     * @param paymentResponse 決済共通リクエスト
     * @param isCancel 取消取引フラグ
     * @throws PaymentException 接続モジュールでエラーが発生した場合
     */
    protected void executeAuthory(PaymentRequest paymentRequest,
        CapsRequestAuthory capsRequestAuthory,
        int cardMedia,
        String[] errCode,
        PaymentResponse paymentResponse,
        boolean isCancel) throws PaymentException {
        Ticket ticket = null;
        CapsResponseAuthory capsResponseAuthory = null;
        ExecuteController cec = ApplicationResource.getInstance()
            .getCapsExecuteController();
        String resultCd = null;
        try {

            // 同時実行処理権限を取得
            ticket = cec.newTicket(getClientCompanyUid());

            // コネクション管理のチェック
            if (ticket == null) {
                throw new PaymentException(errCode[0]);
            }

            // トランザクションの開始
            beginTenantTransaction();

            // 取引履歴/取引の挿入
            insertDealHistroyAndDeal(paymentRequest, capsRequestAuthory, cardMedia);

            try {
                // トランザクションのコミット
                commitTenantTransaction();

                // 決済共通レスポンス設定(接続モジュールリクエスト)
                if (isCancel) {
                    setResponseBeforeCallingExternalForCancel(capsRequestAuthory,
                        paymentResponse);
                } else {
                    setResponseBeforeCallingExternalForAuth(capsRequestAuthory,
                        paymentResponse);
                }

                try {
                    // 接続モジュールの呼び出し
                    capsResponseAuthory =
                        callCapsAuthory(paymentRequest, capsRequestAuthory,
                            cardMedia, errCode, paymentResponse);

                    // 結果コード
                    if (!capsResponseAuthory.isSuccess()) {
                        resultCd = capsResponseAuthory.getResponseCode();
                    } else {
                        resultCd = PaymentErrorCode.SUCCESS;
                    }

                } catch (PaymentException e) {
                    logger.log(e.getErrorCode(), e);
                    resultCd = e.getErrorCode();
                }

                // 外部サービス通信エラー出力
                if (!safeInsertServiceCommErrorHis(capsRequestAuthory, capsResponseAuthory)) {
                    resultCd = getDbErrorCd();
                }

            } catch (HibernateException he) {
                logger.log(getDbErrorCd(), he);
                resultCd = getDbErrorCd();
            }

            // クーポン付加
            setResponseCouponInfo(paymentRequest, paymentResponse);

        } finally {
            try {
                rollbackTenantTransaction(); // コミットされてなければロールバックする

                // 取引履歴/取引の更新
                updateRealDealHistory(resultCd,
                    capsResponseAuthory,
                    paymentResponse);
            } catch (HibernateException e) {
                logger.log(getDbErrorCd(), e);
                resultCd = getDbErrorCd();
            } finally {
                // 同時実行処理権限を解放
                cec.releaseTicket(ticket);
            }
        }

        // 決済共通レスポンス設定(接続モジュールレスポンス)
        if (isCancel) {
            setResponseAfterCallingExternalForCancel(capsResponseAuthory,
                paymentResponse, cardMedia, resultCd);
        } else {
            setResponseAfterCallingExternalForAuth(capsResponseAuthory,
                paymentResponse, cardMedia, resultCd);
        }

    }

    /**
     * <p>
     * 対面取引（オーソリアドバイス取引）実行。
     * </p>
     * <p>※本メソッドコール前に、beginTenantTransaction()を呼び出しておくこと。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequest 接続モジュールリクエスト
     * @param errCode エラーコード
     *            errCode[0] 同時実行超過エラー
     *            errCode[1] 接続モジュールタイムアウトエラー
     *            errCode[2] 接続モジュールエラー
     * @param paymentResponse 決済共通リクエスト
     * @throws PaymentException 接続モジュールでエラーが発生した場合
     */
    protected void executeAuthoryAdvice(PaymentRequest paymentRequest,
        CapsRequestAuthoryAdvice capsRequest,
        String[] errCode,
        PaymentResponse paymentResponse) throws PaymentException {
        CapsResponseAuthoryAdvice capsResponse = null;
        Ticket ticket = null;
        ExecuteController cec = ApplicationResource.getInstance()
            .getCapsExecuteController();
        String resultCd = null;
        try {

            // 同時実行処理権限を取得
            ticket = cec.newTicket(getClientCompanyUid());

            // コネクション管理のチェック
            if (ticket == null) {
                throw new PaymentException(errCode[0]);
            }

            // トランザクションの開始
            beginTenantTransaction();

            // 取引履歴/取引の挿入
            insertDealHistroyAndDealForAuthoryAdvice(paymentRequest, capsRequest);

            // 対面取引の最終操作・対面取引履歴UID を更新
            RealDealDao realDealDao = new RealDealDao(getTenantSession());
            updateLockRealDeal(realDealDao, getRealDealEntity(), null, getRealDealHistoryEntity());

            // トランザクションのコミット
            commitTenantTransaction();

            // 決済共通レスポンス設定
            setResponseForAuthoryAdvice(paymentResponse);

            // 決済共通レスポンス設定(接続モジュールリクエスト)
            setResponseBeforeCallingExternalForAuthoryAdvice(capsRequest,
                paymentResponse);

            try {
                // 接続モジュールの呼び出し
                capsResponse =
                    callCapsAuthoryAdvice(capsRequest, errCode);

                // 結果コード
                if (!capsResponse.isSuccess()) {
                    resultCd = capsResponse.getResponseCode();
                } else {
                    resultCd = PaymentErrorCode.SUCCESS;
                }

            } catch (PaymentException e) {
                logger.log(e.getErrorCode(), e);
                resultCd = e.getErrorCode();
            }

            // 外部サービス通信エラー出力
            if (!safeInsertServiceCommErrorHis(capsRequest, capsResponse)) {
                resultCd = getDbErrorCd();
            }

            // クーポン付加
            setResponseCouponInfo(paymentRequest, paymentResponse);

        } finally {
            try {
                rollbackTenantTransaction(); // コミットされてなければロールバックする

                // 取引履歴/取引の更新
                updateRealDealHistory(resultCd,
                    capsResponse,
                    paymentResponse);
            } catch (HibernateException e) {
                logger.log(getDbErrorCd(), e);
                resultCd = getDbErrorCd();
            } finally {
                // 同時実行処理権限を解放
                cec.releaseTicket(ticket);
            }
        }

        // 決済共通レスポンス設定(接続モジュールレスポンス)
        setResponseAfterCallingExternalForAuthoryAdvice(capsResponse,
            paymentResponse, resultCd);

    }


    /**
    * <p>
    * 取引履歴の挿入と元取引の取引履歴の更新（売上取消（元取引の操作種別が「承認後売上」）実行。
    * </p>
    * <p>※本メソッドコール前に、beginTenantTransaction()を呼び出しておくこと。</p>
    *
    * @param paymentRequest 決済共通リクエスト
    * @param capsRequestAuthory 接続モジュールリクエスト
    * @param cardMedia カード媒体
    * @param errCode エラーコード
    *            errCode[0] 同時実行超過エラー
    *            errCode[1] 接続モジュールタイムアウトエラー
    *            errCode[2] 接続モジュールエラー
    * @param paymentResponse 決済共通リクエスト
    * @throws PaymentException 接続モジュールでエラーが発生した場合
    */
    protected void insertDealHistoryAndUpdateOriDealHistory(PaymentRequest paymentRequest,
        CapsRequestAuthory capsRequestAuthory,
        int cardMedia,
        String[] errCode,
        PaymentResponse paymentResponse) throws PaymentException {

        String resultCd = null;

        try {

            // トランザクションの開始
            beginTenantTransaction();

            // 取引履歴/取引の挿入
            insertDealHistroyAndDeal(paymentRequest, capsRequestAuthory, cardMedia);

            resultCd = PaymentErrorCode.SUCCESS;

            // 決済共通レスポンスの結果コード(正常終了)
            paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
                resultCd);

            try {
                // 対面取引操作の物理ロックのため《対面取引》を参照する
                getLockRealDeal();

                // 取引履歴更新
                updateRealDealHistoryCapFileStatusExcludedPrivateMain(resultCd,
                    DealResultType.SUCCESS,
                    DealResultStatus.SUCCESS,
                    CapFileStatus.EXCLUDED,
                    CapFileExportStatus.EXCLUDED,
                    null,
                    paymentResponse);

                // 売上取消用元取引更新(取消系の処理のみサブクラスに実装あり)
                updateOriginalRealDealHistoryBefore();

                updateUnLockRealDeal(getRealDealEntity(), getRealDealHistoryEntity());

                // トランザクションのコミット
                commitTenantTransaction();

                // 決済共通レスポンス設定(接続モジュールリクエスト)
                setResponseBeforeCallingExternalForCancel(capsRequestAuthory,
                    paymentResponse);

            } catch (HibernateException he) {
                logger.log(getDbErrorCd(), he);
                resultCd = getDbErrorCd();
            }

        } finally {
            try {
                rollbackTenantTransaction(); // コミットされてなければロールバックする
            } catch (HibernateException e) {
                logger.log(getDbErrorCd(), e);
                resultCd = getDbErrorCd();
            }
        }

        // 決済共通レスポンス設定(接続モジュールレスポンス)
        setResponseAfterCallingExternalForCancel(null,
            paymentResponse, cardMedia, resultCd);
    }

    /**
     * <p>
     * 接続モジュールの呼び出し。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param cardMedia カード媒体
     * @param errCode エラーコード
     *            errCode[0] 同時実行超過エラー
     *            errCode[1] 接続モジュールタイムアウトエラー
     *            errCode[2] 接続モジュールエラー
     * @param paymentResponse 決済共通リクエスト
     * @return 接続モジュールレスポンス
     * @throws PaymentException 接続モジュールでエラーが発生した場合
     */
    private CapsResponseAuthory callCapsAuthory(PaymentRequest paymentRequest,
        CapsRequestAuthory capsRequestAuthory,
        int cardMedia,
        String[] errCode,
        PaymentResponse paymentResponse) throws PaymentException {

        CapsResponseAuthory capsResponseAuthory = null;

        try {
            // オーソリ(CAPS)
            CapsClient capsClient = new CapsClient();

            // JIS1またはJIS2情報が設定されている場合、CAPSリクエストから有効期限を除外する
            String jis1Info = paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS1INFO);
            String jis2Info = paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS2INFO);
            if (PaymentValidators.NOT_EMPTY.validate(jis1Info)
                || PaymentValidators.NOT_EMPTY.validate(jis2Info)) {
                capsRequestAuthory.setExpirationDate(null);
            }

            logger.info("executeAuthory commId: " + getCommId()
                + " request: " + CapsLog.createLog(capsRequestAuthory));

            if (CardMedia.MS.getCode() == cardMedia) {
                // オーソリ
                capsResponseAuthory =
                    capsClient.authory(capsRequestAuthory);
            } else if (CardMedia.IC.getCode() == cardMedia) {
                // オーソリ(ARQC)
                capsResponseAuthory =
                    capsClient.authoryArqc(capsRequestAuthory);
            } else {
                // カード媒体情報該当なし
                throw new FatalException("CardMedia is not applicable. CardMedia:" + cardMedia);
            }

            logger.info("executeAuthory commId: " + getCommId()
                + " response: " + CapsLog.createLog(capsResponseAuthory));

            if (!capsResponseAuthory.isSuccess()) {
                logger.log(new PaymentException(capsResponseAuthory.getResponseCode()));
            }
        } catch (CapsClientParameterException e) {
            // 入力データ不正等が発生した場合
            throw new PaymentException(e.getErrorCode(), e);
        } catch (CapsClientTimeoutException e) {
            // タイムアウトエラーが発生した場合
            throw new PaymentException(errCode[1], e);
        } catch (CapsClientException e) {
            // 設定ファイル不正が発生した場合
            throw new PaymentException(errCode[2], e);
        }

        return capsResponseAuthory;
    }

    /**
     * <p>
     * 接続モジュールの呼び出し（オーソリアドバイス電文）。
     * </p>
     *
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param errCode エラーコード
     *            errCode[0] 同時実行超過エラー
     *            errCode[1] 接続モジュールタイムアウトエラー
     *            errCode[2] 接続モジュールエラー
     * @return 接続モジュールレスポンス
     * @throws PaymentException 接続モジュールでエラーが発生した場合
     */
    private CapsResponseAuthoryAdvice callCapsAuthoryAdvice(
        CapsRequestAuthoryAdvice capsRequest,
        String[] errCode) throws PaymentException {

        CapsResponseAuthoryAdvice capsResponse = null;

        try {
            // CAPS接続モジュール
            CapsClient capsClient = new CapsClient();

            logger.info("callCapsAuthoryAdvice commId: " + getCommId()
                + " request: " + CapsLog.createLog(capsRequest));

            // オーソリアドバイス電文
            capsResponse =
                capsClient.authoryAdvice(capsRequest);

            logger.info("callCapsAuthoryAdvice commId: " + getCommId()
                + " response: " + CapsLog.createLog(capsResponse));

            if (!capsResponse.isSuccess()) {
                logger.log(new PaymentException(capsResponse.getResponseCode()));
            }
        } catch (CapsClientParameterException e) {
            // 入力データ不正等が発生した場合
            throw new PaymentException(e.getErrorCode(), e);
        } catch (CapsClientTimeoutException e) {
            // タイムアウトエラーが発生した場合
            throw new PaymentException(errCode[1], e);
        } catch (CapsClientException e) {
            // 設定ファイル不正が発生した場合
            throw new PaymentException(errCode[2], e);
        }

        return capsResponse;
    }

    /**
     * <p>
     * 取引履歴/取引の挿入。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequest CAPS障害取消アドバイスリクエスト
     * @param originalRealDealHistory 元取引履歴情報
     * @throws PaymentException Exception 決済サービス例外
     */
    private void insertDealHistroyAndDeal(PaymentRequest paymentRequest,
        CapsRequestAuthory capsRequestAuthory,
        int cardMedia) throws PaymentException {

        // 取引履歴/取引の挿入
        try {
            insertRealDealHistoryAndDeal(paymentRequest, capsRequestAuthory, cardMedia);
        } catch (ConstraintViolationException ce) {
            if (PaymentConst.Common.ERR_CD_DUPLICATE_KEY_VALUE.equals(ce.getSQLState())) {
                // 一意制約エラーの場合。
                throw new PaymentException(getInsettDealHistoryUniqueConstraintErrorCode(),
                    ce);
            } else {
                throw ce;
            }
        }

    }

    /**
     * <p>
     * 取引履歴/取引の挿入。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param cardMedia ICカード取引チェック
     * @throws PaymentException 例外
     */
    protected void insertRealDealHistoryAndDeal(PaymentRequest paymentRequest,
        CapsRequestAuthory capsRequestAuthory,
        int cardMedia) throws PaymentException {
        // 呼ばれない、実装不要
        throw new FatalException();
    }

    /**
     * <p>
     * 取引履歴/取引の挿入（オーソリアドバイス）。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequest CAPS障害取消アドバイスリクエスト
     * @param originalRealDealHistory 元取引履歴情報
     * @throws PaymentException Exception 決済サービス例外
     */
    private void insertDealHistroyAndDealForAuthoryAdvice(PaymentRequest paymentRequest,
        CapsRequestAuthoryAdvice capsRequest) throws PaymentException {

        // 取引履歴/取引の挿入
        try {
            insertRealDealHistoryAndDealForAuthoryAdvice(paymentRequest, capsRequest);
        } catch (ConstraintViolationException ce) {
            if (PaymentConst.Common.ERR_CD_DUPLICATE_KEY_VALUE.equals(ce.getSQLState())) {
                // 一意制約エラーの場合。
                throw new PaymentException(getInsettDealHistoryUniqueConstraintErrorCode(),
                    ce);
            } else {
                throw ce;
            }
        }

    }

    /**
     * <p>
     * 取引履歴/取引の挿入（オーソリアドバイス）。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequest 接続モジュールリクエスト
     * @throws PaymentException 例外
     */
    protected void insertRealDealHistoryAndDealForAuthoryAdvice(PaymentRequest paymentRequest,
        CapsRequestAuthoryAdvice capsRequest) throws PaymentException {
        // 呼ばれない、実装不要
        throw new FatalException();
    }

    /**
     * <p>
     * 取引の挿入。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param cardMedia ICカード取引チェック
     * @throws PaymentException 例外
     */
    protected void insertRealDeal(PaymentRequest paymentRequest,
        CapsRequestAuthory capsRequestAuthory,
        int cardMedia) throws PaymentException {
        // 呼ばれない、実装不要
        throw new FatalException();
    }

    /**
     * <p>
     * 取引履歴(接続モジュール ギャザリング呼び出し後)の挿入。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequestGathering 接続モジュールリクエスト
     * @throws PaymentException 例外
     */
    protected void insertRealDealHistory(PaymentRequest paymentRequest,
        CapsRequestGathering capsRequestGathering) throws PaymentException {
    }

    /**
     * <p>
     * 元取引履歴(売上取消 接続モジュール呼び出し前)の更新。
     * </p>
     *
     */
    protected void updateOriginalRealDealHistoryBefore() {
    }

    /**
     * <p>
     * 取引履歴/取引(接続モジュール オーソリ呼び出し後)の更新。
     * </p>
     *
     * @param resultCd 結果コード
     * @param capsResponseAuthory 接続モジュールレスポンス
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 例外
     */
    protected void updateRealDealHistory(String resultCd,
        CapsResponseAuthory capsResponseAuthory,
        PaymentResponse paymentResponse) throws PaymentException {

        // 呼ばれない、実装不要
        throw new FatalException();

    }

    /**
     * <p>
     * 取引履歴/取引(接続モジュール オーソリアドバイス呼び出し後)の更新。
     * </p>
     *
     * @param resultCd 結果コード
     * @param capsResponse 接続モジュールレスポンス
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 例外
     */
    protected void updateRealDealHistory(String resultCd,
        CapsResponseAuthoryAdvice capsResponse,
        PaymentResponse paymentResponse) throws PaymentException {

        // 呼ばれない、実装不要
        throw new FatalException();

    }

    /**
     * <p>
     * 取引履歴(接続モジュール ギャザリング呼び出し後)の更新。
     * </p>
     *
     * @param resultCd 結果コード
     * @param capsResponseGathering 接続モジュールレスポンス
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 例外
     */
    protected void updateRealDealHistory(String resultCd,
        CapsResponseGathering capsResponseGathering,
        PaymentResponse paymentResponse) throws PaymentException {

        // 呼ばれない、実装不要
        throw new FatalException();
    }

    /**
     * <p>
     * 取引履歴/取引の挿入。
     * (オーソリ（IC認証要求）、オーソリ売上)
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param cardMedia ICカード取引チェック
     * @throws PaymentException 例外
     */
    protected void insertRealDealHistoryAndDealForAuth(PaymentRequest paymentRequest,
        CapsRequestAuthory capsRequestAuthory,
        int cardMedia) throws PaymentException {

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        // 取引
        RealDealEntity realDealEntity = new RealDealEntity();
        RealDealDao realDealDao = new RealDealDao(getTenantSession());

        // 取引履歴
        RealDealHistoryEntity entity = new RealDealHistoryEntity();
        RealDealHistoryDao dao = new RealDealHistoryDao(getTenantSession());


        /* 取引 */

        // ロックフラグ
        realDealEntity.setLock(true);   // ロック中
        // 最終操作_対面取引履歴UID
        // D-021で挿入した（これから挿入する）《対面取引履歴》.対面取引履歴UID　を設定したいが、
        // 値を設定すると外部キー制約にかかるため、一旦、nullでSAVEする。
        realDealEntity.setLastOperationRealDealHistoryEntity(null);
        // 最終成功操作・対面取引履歴UID
        realDealEntity.setLastSuccessOperationRealDealHistoryEntity(null);
        // 最終成功アドバイス_対面取引履歴UID
        realDealEntity.setLastSuccessAdviceRealDealHistoryEntity(null);
        // 登録日時
        realDealEntity.setRegisteredDate(now);
        // 登録ユーザUID
        realDealEntity.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        realDealEntity.setModifiedDate(now);
        // 更新ユーザ
        realDealEntity.setModifyUserEntity(getClientCompanyUser());

        // 取引の挿入（SAVE）
        realDealDao.save(realDealEntity);


        /* 取引履歴 */

        // 対面取引履歴UID
        //entity.setRealDealHistoryUid(nextRealDealHisUid);

        // カード会社
        CreditCardCoEntity creditCardCoEntity =
            getCreditCardCoEntityInfo(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN),
                getTerminalEntity().getTerminalId(), false,
                paymentRequest.getValue(PaymentRequest.Keys.Credit.KID));

        // 提携カード
        AffiliatedCardEntity affiliatedCardEntity =
            getAffiliatedCardEntityInfo(
                capsRequestAuthory.getIndcCompCode(),
                paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN),
                paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE),
                getTerminalEntity().getTerminalId(),
                false,
                paymentRequest.getValue(PaymentRequest.Keys.Credit.KID),
                creditCardCoEntity);

        // 提携カードフラグ
        boolean affFlg = isAffCardFlagInfo(affiliatedCardEntity);

        // 端末識別番号（TID）
        entity.setTerminalIdNoTid(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMINALID),
            PaymentValidators.Credit2.TERMINALID));
        // 端末送信時刻
        entity.setTerminalSendDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.TRADEDATE),
                PaymentValidators.Credit2.TRADEDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 取引金額（要求）
        // [メモ] ph1から、CAPSリクエストから取得する設計だが実装はリクエストから取得している。 → 実質リクエストのデータと同じため動作的には問題なし。
        entity.setDealAmountRequest(DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.AMOUNT),
            PaymentValidators.Credit2.AMOUNT));
        // 有効期限
        entity.setExpirationDate(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.EXPIRATIONDATE),
            PaymentValidators.Credit2.EXPIRATIONDATE));
        // POSデータコード
        entity.setPosDataCd(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSDATACODE),
            PaymentValidators.Credit2.POSDATACODE));
        // 国内使用予約域－端末処理通番
        entity.setDomesticTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // 国内使用予約域－税・その他
        entity.setDomesticTaxOther(null);
        // 国内使用予約域－承認番号
        entity.setDomesticAuthorizationNo(null);
        // 国内使用予約域－伝票番号
        entity.setDomesticPaymentNo(null);
        // 国内使用予約域－支払方法（分割回数）
        entity.setDomesticPayInstallmentCnt(
            DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.INSTALLMENTSTIMES),
                PaymentValidators.Credit2.INSTALLMENTSTIMES));
        // 国内使用予約域－支払方法（支払開始月）
        int payModeValue = Integer.parseInt(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE));
        Integer installmentstimes = DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.INSTALLMENTSTIMES),
            PaymentValidators.Credit2.INSTALLMENTSTIMES);
        // 国内使用予約域－支払方法（支払開始月）
        Integer domesticPayStartMonth = DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.PAYSTARTMONTH),
            PaymentValidators.Credit2.PAYSTARTMONTH);
        if ((payModeValue == CreditPaymentType.LUMP.getUid()
            || payModeValue == CreditPaymentType.BONUS_LUMP.getUid()
            || payModeValue == CreditPaymentType.REVOLVING.getUid())) {
            // 支払区分が、一括、ボーナス一括、リボ払いの場合、分割回数をセットしない。
            entity.setDomesticPayInstallmentCnt(null);
            // 支払区分が、一括、ボーナス一括、リボ払いの場合、支払い開始月をセットしない。
            entity.setDomesticPayStartMonth(null);
        } else {
            // 支払方法が、ボーナス併用、分割　で、支払開始月が空の場合、"00"を設定する。
            if (null == domesticPayStartMonth) {
                domesticPayStartMonth = 0;
            }
            entity.setDomesticPayStartMonth(domesticPayStartMonth);
            entity.setDomesticPayInstallmentCnt(installmentstimes);
        }
        // 国内使用予約域－ボーナス回数
        entity.setDomesticBonusTimes(null);
        // 国内使用予約域－ボーナス月1
        entity.setDomesticBonusMonth1(null);
        // 国内使用予約域－ボーナス月2
        entity.setDomesticBonusMonth2(null);
        // 国内使用予約域－ボーナス月3
        entity.setDomesticBonusMonth3(null);
        // 国内使用予約域－ボーナス月4
        entity.setDomesticBonusMonth4(null);
        // 国内使用予約域－ボーナス月5
        entity.setDomesticBonusMonth5(null);
        // 国内使用予約域－ボーナス月6
        entity.setDomesticBonusMonth6(null);
        // 国内使用予約域－初回金額/分割金額1/ボーナス金額1
        entity.setDomesticAmount1(null);
        // 国内使用予約域－支払金額2/ボーナス金額2
        entity.setDomesticAmount2(null);
        // 国内使用予約域－支払金額3/ボーナス金額3
        entity.setDomesticAmount3(null);
        // 国内使用予約域－支払金額4/ボーナス金額4
        entity.setDomesticAmount4(null);
        // 国内使用予約域－支払金額5/ボーナス金額5
        entity.setDomesticAmount5(null);
        // 国内使用予約域－支払金額6/ボーナス金額6
        entity.setDomesticAmount6(null);
        // POSエントリーモード
        entity.setPosEntryMode(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSENTRYMODE),
            PaymentValidators.Credit2.POSENTRYMODE));
        // オフ/オン区分
        entity.setOffOnType(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.ONOFFTYPE),
            PaymentValidators.Credit2.ONOFFTYPE));
        // チップ・コンディションコード
        entity.setChipConditionCode(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.CHIPCONDITONCD),
            PaymentValidators.Credit2.CHIPCONDITONCD));
        // ブランド識別
        entity.setBlandIdentification(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.BRANDIDENTIFICATION),
            PaymentValidators.Credit2.BRANDIDENTIFICATION));
        // 強制オンライン
        entity.setForcedOnline(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.FORCEDONLINE),
            PaymentValidators.Credit2.FORCEDONLINE));
        // 強制承認
        entity.setForcedApproval(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.FORCEDAUTHENTICATION),
            PaymentValidators.Credit2.FORCEDAUTHENTICATION));
        // 処理レベル
        entity.setTransactionLevel(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.PROCESSINGLEVEL),
            PaymentValidators.Credit2.PROCESSINGLEVEL));
        // 決済連動用ユニーク番号
        if (getClientCompanyEntity().isPaymentLinkUseFlg()) {
            entity.setPayLinkUniqueNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                PaymentValidators.Credit2.SETTLEMENTINTERLOCKINGUNIQUENO));
        }
        // POS番号
        entity.setPosNo(null);
        // POSレシート番号
        entity.setPosReceiptNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSRECEIPTNO),
            PaymentValidators.Credit2.POSRECEIPTNO));
        // 予備（要求）
        entity.setReserveRequest(null);
        // 業務コード
        entity.setBizCd(null);
        // 被仕向会社コード（加盟店契約会社コード）
        entity.setDstCoCdMemStoreCoCd(capsRequestAuthory.getIndcCompCode());
        // プロセシングコード
        entity.setProcessingCd(capsRequestAuthory.getProcessingCode());
        // 現地取引日時（取引日時）
        entity.setLocalDealDateDealDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE),
                PaymentValidators.Credit2.LOCALDEALDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 収集日
        entity.setCollectionDate(null);
        // 商品コード
        entity.setItemCd(capsRequestAuthory.getCmdtCode());
        // ファンクションコード
        entity.setFunctionCd(Integer.parseInt(capsRequestAuthory.getFunctionCode()));
        // 加盟店業種コード
        entity.setMemberStoreCategoryCd(capsRequestAuthory.getMbrStoreTypeCode());
        // 加盟店会社コード
        entity.setMemberStoreCompanyCd(capsRequestAuthory.getMbrStoreCompCode());
        // 加盟店端末番号
        entity.setMemberStoreTerminalNo(capsRequestAuthory.getMbrStoreTermNo());
        // 加盟店番号
        entity.setMemberStoreNo(capsRequestAuthory.getMbrStoreNo());
        // オリジナルデータエレメント
        entity.setOriginalDataElement(null);
        // ICカード関連データ長とICカード関連データ
        if (cardMedia == CardMedia.IC.getCode()) {
            entity.setIcCreditCardRelatedSize(Integer.parseInt(capsRequestAuthory.getiCCardDataSize()));
            entity.setIcCreditCardRelatedData(encryptIcCardInfo(capsRequestAuthory.getiCCardData()));
        } else {
            entity.setIcCreditCardRelatedSize(null);
            entity.setIcCreditCardRelatedData(null);
        }
        // 国内使用予約域－端末識別番号
        entity.setDomesticTerminalIdNo(CapsRequestBase.getTerminalIdNo(
            capsRequestAuthory.getLocalUsedResrvArea()));
        // カードネット拡張使用域－取消用元取引銀聯番号（C03）
        entity.setCardnetRevGinrenNo(null);
        // カードネット拡張使用域－取消用元取引銀聯処理日時（C04）
        entity.setCardnetRevGinrenProcDate(null);
        // カードネット拡張使用域－取消用元取引銀聯承認番号（C05）
        entity.setCardnetRevGinrenAuthNo(null);
        // レスポンスコード
        entity.setResponseCd(null);
        // アクションコード
        entity.setActionCd(null);
        // 取引金額（応答）
        entity.setDealAmountResponse(null);
        // システムトレースオーディットナンバ
        entity.setSystemsTraceAuditNumber(null);
        // 精査日
        entity.setCheckDay(null);
        // リトリーバルリファレンスナンバ
        entity.setRetrievalRefNumber(null);
        // 承認コード
        entity.setAuthorizationCd(null);
        // アクションコード（JCN）
        entity.setActionCdJcn(null);
        // 国内レスポンスコード
        entity.setDomesticResponseCd(null);
        // オーソリ判定センターID
        entity.setAuthoriDecisionCenterId(null);
        // 個社使用予約域
        entity.setCompanyUseReserveArea(null);
        // 結果コード
        entity.setResultCd(null);
        // 予備（応答）
        entity.setReserveResponse(null);
        // 取引結果種別
        entity.setDealResultType(DealResultType.SUCCESS.getCode());
        // 加盟店名称
        entity.setMemberStoreName(getStoreEntity().getMemberStoreName());
        // 加盟店名称（カナ）
        entity.setMemberStoreNameKana(getStoreEntity().getMemberStoreNameKana());
        // 元取引対面取引履歴UID
        entity.setOriginalRealDealHistUid(null);
        // 所属ID
        entity.setDptId(getDepartmentEntity().getDepartmentId());
        // 店舗ID
        entity.setStoreId(getStoreEntity().getStoreId());
        // 端末ID
        entity.setTerminalId(getTerminalEntity().getTerminalId());
        // 端末処理通番
        entity.setTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // カード番号
        String cardNo = getSafePan(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.PAN));
        // カード番号（暗号化）
        entity.setCardNoEncryption(encryptPan(cardNo));
        // カード番号（マスク）
        entity.setCardNoMask(CardNoUtility.maskWithoutFirst6Last4(cardNo));
        // カード番号（下4桁）
        entity.setCardNoLast4digits(CardNoUtility.getLast4digits(cardNo));
        // 提携カードフラグ
        entity.setAffiliatedCardFlg(affFlg);
        // 管理画面表示フラグ
        entity.setOperationDisplayFlg(OperationDisplayFlg.OPERATIONDISPLAY.getCode());
        // レジクーポン発行フラグ
        entity.setCouponReportFlg(null);
        // レジクーポン企画番号1~10
        entity.setCouponPromotionNo1(null);
        entity.setCouponPromotionNo2(null);
        entity.setCouponPromotionNo3(null);
        entity.setCouponPromotionNo4(null);
        entity.setCouponPromotionNo5(null);
        entity.setCouponPromotionNo6(null);
        entity.setCouponPromotionNo7(null);
        entity.setCouponPromotionNo8(null);
        entity.setCouponPromotionNo9(null);
        entity.setCouponPromotionNo10(null);
        // 所属選択肢名1
        entity.setDptSelectItemName1(getDptSelectItemName1());
        // 所属選択肢名2
        entity.setDptSelectItemName2(getDptSelectItemName2());
        // 店舗選択肢名1
        entity.setStoreSelectItemName1(getStoreSelectItemName1());
        // 店舗選択肢名2
        entity.setStoreSelectItemName2(getStoreSelectItemName2());
        // 端末選択肢名1
        entity.setTerminalSelectItemName1(getTerminalSelectItemName1());
        // 端末選択肢名2
        entity.setTerminalSelectItemName2(getTerminalSelectItemName2());
        // 決済手段
        entity.setPaymentWayUid(getPaymentWay().getUid());
        // 決済種別
        entity.setPaymentTypeUid(getPaymentType().getUid());
        // 取引結果状態(処理中)
        entity.setDealResultStatusUid(DealResultStatus.OPERATING.getUid());
        // 売上ファイル状態(対象外)
        entity.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
        // 売上ファイル送信状態(対象外)
        entity.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
        // 支払区分
        entity.setCreditPaymentTypeUid(DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.PAYMODE),
            PaymentValidators.Credit2.PAYMODE));
        // 対面取引状態
        entity.setRealDealStatusUid(getRealDealStatus().getUid());
        // 取引種別
        entity.setDealTypeUid(getDealType().getUid());
        // 操作種別
        entity.setOperateTypeUid(getOperateType().getUid());
        // カード会社UID
        entity.setCreditCardCoEntity(creditCardCoEntity);
        // 提携カードUID
        entity.setAffiliatedCardEntity(affiliatedCardEntity);
        // 端末UID
        entity.setTerminalEntity(getTerminalEntity());
        // 登録日時
        entity.setRegisteredDate(now);
        // 登録ユーザUID
        entity.setRegisterUserEntity(getClientCompanyUser());
        // IC対応端末区分
        if (creditTerminalEntity != null && creditTerminalEntity.getIcTerminalTypeUid() != null) {
            entity.setIcTerminalType(creditTerminalEntity.getIcTerminalTypeUid().toString());
        } else {
            entity.setIcTerminalType(null);
        }
        // 対面取引UID
        entity.setRealDealUid(realDealEntity.getRealDealUid());
        // CAPS送信済フラグ
        entity.setCapsSentFlg(true);
        // 要求取消フラグ
        entity.setRevokeFlg(false);
        // 更新日時
        entity.setModifiedDate(now);
        // 更新ユーザ
        entity.setModifyUserEntity(getClientCompanyUser());
        // 端末出力データ(※使わないですが、NOT NULL制限がありのため０Byte設定する)
        entity.setTerminalOutputData(ArrayUtils.toObject(new byte[0]));

        // 取引履歴の挿入（SAVE,FLUSH)
        dao.insert(entity);

        // nullでSAVEした値を、
        // D-021で挿入した《対面取引履歴》.対面取引履歴UID　で更新する。
        realDealEntity.setLastOperationRealDealHistoryEntity(entity);
        // 取引の挿入(SAVE,FLUSH)
        realDealDao.insert(realDealEntity);


        // 通信履歴の出力（端末-GW間[応答]）、取引の更新のために保持する。
        setRealDealEntity(realDealEntity);

        // 通信履歴の出力（端末-GW間[応答]）、取引履歴の更新のために保持する。
        setRealDealHistoryEntity(entity);
    }

    /**
     * <p>
     * 取引履歴の挿入。
     * (オーソリアドバイス (取引承認))
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequest 接続モジュールリクエスト
     * @param originalRealDealHistoryEntity 元取引履歴情報
     * @throws PaymentException 例外
     */
    protected void insertRealDealHistoryForAuthoryAdvice(PaymentRequest paymentRequest,
        CapsRequestAuthoryAdvice capsRequest,
        RealDealHistoryEntity originalRealDealHistoryEntity) throws PaymentException {

        RealDealHistoryEntity entity = new RealDealHistoryEntity();
        RealDealHistoryDao dao = new RealDealHistoryDao(getTenantSession());

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        // 端末識別番号（TID）
        entity.setTerminalIdNoTid(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMINALID),
            PaymentValidators.Credit2.TERMINALID));
        // 端末送信時刻
        entity.setTerminalSendDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.TRADEDATE),
                PaymentValidators.Credit2.TRADEDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 取引金額（要求）
        entity.setDealAmountRequest(Integer.parseInt(capsRequest.getAmount()));
        // 有効期限
        entity.setExpirationDate(originalRealDealHistoryEntity.getExpirationDate());
        // POSデータコード
        entity.setPosDataCd(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSDATACODE),
            PaymentValidators.Credit2.POSDATACODE));
        // 国内使用予約域－端末処理通番
        entity.setDomesticTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // 国内使用予約域－税・その他
        entity.setDomesticTaxOther(null);
        // 国内使用予約域－承認番号
        entity.setDomesticAuthorizationNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.APPROVENO),
            PaymentValidators.Credit2.APPROVENO));
        // 国内使用予約域－伝票番号
        entity.setDomesticPaymentNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.SALENUM),
            PaymentValidators.Credit2.SALENUM_REAL));
        // 国内使用予約域－支払方法（分割回数）
        entity.setDomesticPayInstallmentCnt(null);
        // 国内使用予約域－支払方法（支払開始月）
        entity.setDomesticPayStartMonth(null);
        // 国内使用予約域－ボーナス回数
        entity.setDomesticBonusTimes(null);
        // 国内使用予約域－ボーナス月1
        entity.setDomesticBonusMonth1(null);
        // 国内使用予約域－ボーナス月2
        entity.setDomesticBonusMonth2(null);
        // 国内使用予約域－ボーナス月3
        entity.setDomesticBonusMonth3(null);
        // 国内使用予約域－ボーナス月4
        entity.setDomesticBonusMonth4(null);
        // 国内使用予約域－ボーナス月5
        entity.setDomesticBonusMonth5(null);
        // 国内使用予約域－ボーナス月6
        entity.setDomesticBonusMonth6(null);
        // 国内使用予約域－初回金額/分割金額1/ボーナス金額1
        entity.setDomesticAmount1(null);
        // 国内使用予約域－支払金額2/ボーナス金額2
        entity.setDomesticAmount2(null);
        // 国内使用予約域－支払金額3/ボーナス金額3
        entity.setDomesticAmount3(null);
        // 国内使用予約域－支払金額4/ボーナス金額4
        entity.setDomesticAmount4(null);
        // 国内使用予約域－支払金額5/ボーナス金額5
        entity.setDomesticAmount5(null);
        // 国内使用予約域－支払金額6/ボーナス金額6
        entity.setDomesticAmount6(null);
        // POSエントリーモード
        entity.setPosEntryMode(originalRealDealHistoryEntity.getPosEntryMode());
        // オフ/オン区分
        entity.setOffOnType(originalRealDealHistoryEntity.getOffOnType());
        // チップ・コンディションコード
        entity.setChipConditionCode(originalRealDealHistoryEntity.getChipConditionCode());
        // ブランド識別
        entity.setBlandIdentification(originalRealDealHistoryEntity.getBlandIdentification());
        // 強制オンライン
        entity.setForcedOnline(originalRealDealHistoryEntity.getForcedOnline());
        // 強制承認
        entity.setForcedApproval(originalRealDealHistoryEntity.getForcedApproval());
        // 処理レベル
        entity.setTransactionLevel(originalRealDealHistoryEntity.getTransactionLevel());
        // 決済連動用ユニーク番号
        if (getClientCompanyEntity().isPaymentLinkUseFlg()) {
            entity.setPayLinkUniqueNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                PaymentValidators.Credit2.SETTLEMENTINTERLOCKINGUNIQUENO));
        }
        // POS番号
        entity.setPosNo(null);
        // POSレシート番号
        entity.setPosReceiptNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSRECEIPTNO),
            PaymentValidators.Credit2.POSRECEIPTNO));
        // 予備（要求）
        entity.setReserveRequest(null);
        // 業務コード
        entity.setBizCd(null);
        // 被仕向会社コード（加盟店契約会社コード）
        entity.setDstCoCdMemStoreCoCd(capsRequest.getIndcCompCode());
        // プロセシングコード
        entity.setProcessingCd(capsRequest.getProcessingCode());
        // 現地取引日時（取引日時）
        entity.setLocalDealDateDealDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE),
                PaymentValidators.Credit2.LOCALDEALDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 収集日
        entity.setCollectionDate(null);
        // 商品コード
        entity.setItemCd(capsRequest.getCmdtCode());
        // ファンクションコード
        entity.setFunctionCd(Integer.parseInt(capsRequest.getFunctionCode()));
        // 加盟店業種コード
        entity.setMemberStoreCategoryCd(capsRequest.getMbrStoreTypeCode());
        // 加盟店会社コード
        entity.setMemberStoreCompanyCd(capsRequest.getMbrStoreCompCode());
        // 加盟店端末番号
        entity.setMemberStoreTerminalNo(capsRequest.getMbrStoreTermNo());
        // 加盟店番号
        entity.setMemberStoreNo(capsRequest.getMbrStoreNo());
        // ICカード関連データ長
        entity.setIcCreditCardRelatedSize(Integer.parseInt(capsRequest.getiCCardDataSize()));
        // ICカード関連データ
        entity.setIcCreditCardRelatedData(encryptIcCardInfo(capsRequest.getiCCardData()));
        // オリジナルデータエレメント
        entity.setOriginalDataElement(null);
        // 国内使用予約域－端末識別番号
        entity.setDomesticTerminalIdNo(CapsRequestBase.getTerminalIdNo(
            capsRequest.getLocalUsedResrvArea()));
        // カードネット拡張使用域－取消用元取引銀聯番号（C03）
        entity.setCardnetRevGinrenNo(null);
        // カードネット拡張使用域－取消用元取引銀聯処理日時（C04）
        entity.setCardnetRevGinrenProcDate(null);
        // カードネット拡張使用域－取消用元取引銀聯承認番号（C05）
        entity.setCardnetRevGinrenAuthNo(null);
        // レスポンスコード
        entity.setResponseCd(null);
        // アクションコード
        entity.setActionCd(null);
        // 取引金額（応答）
        entity.setDealAmountResponse(null);
        // システムトレースオーディットナンバ
        entity.setSystemsTraceAuditNumber(null);
        // 精査日
        entity.setCheckDay(null);
        // リトリーバルリファレンスナンバ
        entity.setRetrievalRefNumber(null);
        // 承認コード
        entity.setAuthorizationCd(null);
        // アクションコード（JCN）
        entity.setActionCdJcn(null);
        // 国内レスポンスコード
        entity.setDomesticResponseCd(null);
        // オーソリ判定センターID
        entity.setAuthoriDecisionCenterId(null);
        // 個社使用予約域
        entity.setCompanyUseReserveArea(null);
        // 結果コード
        entity.setResultCd(null);
        // 予備（応答）
        entity.setReserveResponse(null);
        // 取引結果種別
        entity.setDealResultType(DealResultType.SUCCESS.getCode());
        // 加盟店名称
        entity.setMemberStoreName(getStoreEntity().getMemberStoreName());
        // 加盟店名称（カナ）
        entity.setMemberStoreNameKana(getStoreEntity().getMemberStoreNameKana());
        // 元取引対面取引履歴UID
        entity.setOriginalRealDealHistUid(null);
        // 所属ID
        entity.setDptId(getDepartmentEntity().getDepartmentId());
        // 店舗ID
        entity.setStoreId(getStoreEntity().getStoreId());
        // 端末ID
        entity.setTerminalId(getTerminalEntity().getTerminalId());
        // 端末処理通番
        entity.setTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // カード番号（暗号化）
        entity.setCardNoEncryption(originalRealDealHistoryEntity.getCardNoEncryption());
        // カード番号（マスク）
        entity.setCardNoMask(originalRealDealHistoryEntity.getCardNoMask());
        // カード番号（下4桁）
        entity.setCardNoLast4digits(originalRealDealHistoryEntity.getCardNoLast4digits());
        // 提携カードフラグ
        entity.setAffiliatedCardFlg(originalRealDealHistoryEntity.isAffiliatedCardFlg());
        // 管理画面表示フラグ
        entity.setOperationDisplayFlg(OperationDisplayFlg.OPERATIONDISPLAY.getCode());
        // レジクーポン企画番号1~10
        entity.setCouponPromotionNo1(null);
        entity.setCouponPromotionNo2(null);
        entity.setCouponPromotionNo3(null);
        entity.setCouponPromotionNo4(null);
        entity.setCouponPromotionNo5(null);
        entity.setCouponPromotionNo6(null);
        entity.setCouponPromotionNo7(null);
        entity.setCouponPromotionNo8(null);
        entity.setCouponPromotionNo9(null);
        entity.setCouponPromotionNo10(null);
        // 所属選択肢名1
        entity.setDptSelectItemName1(getDptSelectItemName1());
        // 所属選択肢名2
        entity.setDptSelectItemName2(getDptSelectItemName2());
        // 店舗選択肢名1
        entity.setStoreSelectItemName1(getStoreSelectItemName1());
        // 店舗選択肢名2
        entity.setStoreSelectItemName2(getStoreSelectItemName2());
        // 端末選択肢名1
        entity.setTerminalSelectItemName1(getTerminalSelectItemName1());
        // 端末選択肢名2
        entity.setTerminalSelectItemName2(getTerminalSelectItemName2());
        // 決済手段
        entity.setPaymentWayUid(getPaymentWay().getUid());
        // 決済種別
        entity.setPaymentTypeUid(getPaymentType().getUid());
        // 取引結果状態(処理中)
        entity.setDealResultStatusUid(DealResultStatus.OPERATING.getUid());
        // 売上ファイル状態(対象外)
        entity.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
        // 売上ファイル送信状態(対象外)
        entity.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
        // 支払区分
        entity.setCreditPaymentTypeUid(originalRealDealHistoryEntity.getCreditPaymentTypeUid());
        // 対面取引状態
        entity.setRealDealStatusUid(getRealDealStatus().getUid());
        // 取引種別
        entity.setDealTypeUid(getDealType().getUid());
        // 操作種別
        entity.setOperateTypeUid(getOperateType().getUid());
        // カード会社UID
        entity.setCreditCardCoEntity(originalRealDealHistoryEntity.getCreditCardCoEntity());
        // 提携カードUID
        entity.setAffiliatedCardEntity(originalRealDealHistoryEntity.getAffiliatedCardEntity());
        // 端末UID
        entity.setTerminalEntity(getTerminalEntity());
        // CAPS送信済フラグ
        entity.setCapsSentFlg(true);
        // 要求取消フラグ
        entity.setRevokeFlg(false);
        // IC対応端末区分
        if (creditTerminalEntity != null && creditTerminalEntity.getIcTerminalTypeUid() != null) {
            entity.setIcTerminalType(creditTerminalEntity.getIcTerminalTypeUid().toString());
        } else {
            entity.setIcTerminalType(null);
        }
        // 対面取引UID
        entity.setRealDealUid(getOriginalRealDealHistoryEntity().getRealDealUid());
        // 登録日時
        entity.setRegisteredDate(now);
        // 登録ユーザUID
        entity.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        entity.setModifiedDate(now);
        // 更新ユーザ
        entity.setModifyUserEntity(getClientCompanyUser());
        // 端末出力データ(※使わないですが、NOT NULL制限がありのため０Byte設定する)
        entity.setTerminalOutputData(ArrayUtils.toObject(new byte[0]));

        // 取引履歴の挿入
        dao.insert(entity);

        // 通信履歴の出力（端末-GW間[応答]）、取引履歴の更新のために保持する。
        setRealDealHistoryEntity(entity);

    }

    /**
     * <p>
     * 取引履歴/取引の挿入。
     * (オーソリアドバイス(取引拒否(1st)))
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequest 接続モジュールリクエスト
     * @param originalRealDealHistoryEntity 元取引履歴情報
     * @throws PaymentException 例外
     */
    protected void insertRealDealHistoryAndDealForAuthoryAdviceDealReject1st(PaymentRequest paymentRequest,
        CapsRequestAuthoryAdvice capsRequest,
        RealDealHistoryEntity originalRealDealHistoryEntity) throws PaymentException {

        // 取引
        RealDealEntity realDealEntity = new RealDealEntity();
        RealDealDao realDealDao = new RealDealDao(getTenantSession());

        // 取引履歴
        RealDealHistoryEntity entity = new RealDealHistoryEntity();
        RealDealHistoryDao dao = new RealDealHistoryDao(getTenantSession());

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        /* 取引 */

        // ロックフラグ
        realDealEntity.setLock(true);   // ロック中
        // 最終操作_対面取引履歴UID
        // D-021で挿入した（これから挿入する）《対面取引履歴》.対面取引履歴UID　を設定したいが、
        // 値を設定すると外部キー制約にかかるため、一旦、nullで挿入する。
        realDealEntity.setLastOperationRealDealHistoryEntity(null);
        // 最終成功操作・対面取引履歴UID
        realDealEntity.setLastSuccessOperationRealDealHistoryEntity(null);
        // 最終成功アドバイス_対面取引履歴UID
        realDealEntity.setLastSuccessAdviceRealDealHistoryEntity(null);
        // 登録日時
        realDealEntity.setRegisteredDate(now);
        // 登録ユーザUID
        realDealEntity.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        realDealEntity.setModifiedDate(now);
        // 更新ユーザ
        realDealEntity.setModifyUserEntity(getClientCompanyUser());

        // 取引の挿入
        realDealDao.insert(realDealEntity);


        /* 取引履歴 */

        // カード会社
        CreditCardCoEntity creditCardCoEntity =
            getCreditCardCoEntityInfo(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN),
                getTerminalEntity().getTerminalId(), false,
                null);

        // 提携カード
        AffiliatedCardEntity affiliatedCardEntity =
            getAffiliatedCardEntityInfo(
                capsRequest.getIndcCompCode(),
                paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN),
                paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE),
                getTerminalEntity().getTerminalId(),
                false,
                null,
                null);

        // 提携カードフラグ
        boolean affFlg = isAffCardFlagInfo(affiliatedCardEntity);

        // 端末識別番号（TID）
        entity.setTerminalIdNoTid(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMINALID),
            PaymentValidators.Credit2.TERMINALID));
        // 端末送信時刻
        entity.setTerminalSendDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.TRADEDATE),
                PaymentValidators.Credit2.TRADEDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 取引金額（要求）
        entity.setDealAmountRequest(Integer.parseInt(capsRequest.getAmount()));
        // 有効期限
        entity.setExpirationDate(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.EXPIRATIONDATE),
            PaymentValidators.Credit2.EXPIRATIONDATE));
        // POSデータコード
        entity.setPosDataCd(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSDATACODE),
            PaymentValidators.Credit2.POSDATACODE));
        // 国内使用予約域－端末処理通番
        entity.setDomesticTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // 国内使用予約域－税・その他
        entity.setDomesticTaxOther(null);
        // 国内使用予約域－承認番号
        entity.setDomesticAuthorizationNo(null);
        // 国内使用予約域－伝票番号
        entity.setDomesticPaymentNo(null);
        // 国内使用予約域－支払方法（分割回数）
        // 国内使用予約域－支払方法（支払開始月）
        int payModeValue = Integer.parseInt(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE));
        Integer installmentstimes = DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.INSTALLMENTSTIMES),
            PaymentValidators.Credit2.INSTALLMENTSTIMES);
        Integer domesticPayStartMonth = DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.PAYSTARTMONTH),
            PaymentValidators.Credit2.PAYSTARTMONTH);
        if ((payModeValue == CreditPaymentType.LUMP.getUid()
            || payModeValue == CreditPaymentType.BONUS_LUMP.getUid()
            || payModeValue == CreditPaymentType.REVOLVING.getUid())) {
            // 支払区分が、一括、ボーナス一括、リボ払いの場合、分割回数をセットしない。
            entity.setDomesticPayInstallmentCnt(null);
            // 支払区分が、一括、ボーナス一括、リボ払いの場合、支払い開始月をセットしない。
            entity.setDomesticPayStartMonth(null);
        } else {
            // 支払方法が、ボーナス併用、分割　で、支払開始月が空の場合、"00"を設定する。
            if (null == domesticPayStartMonth) {
                domesticPayStartMonth = 0;
            }
            entity.setDomesticPayStartMonth(domesticPayStartMonth);
            entity.setDomesticPayInstallmentCnt(installmentstimes);
        }

        // 国内使用予約域－ボーナス回数
        entity.setDomesticBonusTimes(null);
        // 国内使用予約域－ボーナス月1
        entity.setDomesticBonusMonth1(null);
        // 国内使用予約域－ボーナス月2
        entity.setDomesticBonusMonth2(null);
        // 国内使用予約域－ボーナス月3
        entity.setDomesticBonusMonth3(null);
        // 国内使用予約域－ボーナス月4
        entity.setDomesticBonusMonth4(null);
        // 国内使用予約域－ボーナス月5
        entity.setDomesticBonusMonth5(null);
        // 国内使用予約域－ボーナス月6
        entity.setDomesticBonusMonth6(null);
        // 国内使用予約域－初回金額/分割金額1/ボーナス金額1
        entity.setDomesticAmount1(null);
        // 国内使用予約域－支払金額2/ボーナス金額2
        entity.setDomesticAmount2(null);
        // 国内使用予約域－支払金額3/ボーナス金額3
        entity.setDomesticAmount3(null);
        // 国内使用予約域－支払金額4/ボーナス金額4
        entity.setDomesticAmount4(null);
        // 国内使用予約域－支払金額5/ボーナス金額5
        entity.setDomesticAmount5(null);
        // 国内使用予約域－支払金額6/ボーナス金額6
        entity.setDomesticAmount6(null);
        // POSエントリーモード
        entity.setPosEntryMode(null);
        // オフ/オン区分
        entity.setOffOnType(null);
        // チップ・コンディションコード
        entity.setChipConditionCode(null);
        // ブランド識別
        entity.setBlandIdentification(null);
        // 強制オンライン
        entity.setForcedOnline(null);
        // 強制承認
        entity.setForcedApproval(null);
        // 処理レベル
        entity.setTransactionLevel(null);
        // 決済連動用ユニーク番号
        if (getClientCompanyEntity().isPaymentLinkUseFlg()) {
            entity.setPayLinkUniqueNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                PaymentValidators.Credit2.SETTLEMENTINTERLOCKINGUNIQUENO));
        }
        // POS番号
        entity.setPosNo(null);
        // POSレシート番号
        entity.setPosReceiptNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSRECEIPTNO),
            PaymentValidators.Credit2.POSRECEIPTNO));
        // 予備（要求）
        entity.setReserveRequest(null);
        // 業務コード
        entity.setBizCd(null);
        // 被仕向会社コード（加盟店契約会社コード）
        entity.setDstCoCdMemStoreCoCd(capsRequest.getIndcCompCode());
        // プロセシングコード
        entity.setProcessingCd(capsRequest.getProcessingCode());
        // 現地取引日時（取引日時）
        entity.setLocalDealDateDealDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE),
                PaymentValidators.Credit2.LOCALDEALDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 収集日
        entity.setCollectionDate(null);
        // 商品コード
        entity.setItemCd(capsRequest.getCmdtCode());
        // ファンクションコード
        entity.setFunctionCd(Integer.parseInt(capsRequest.getFunctionCode()));
        // 加盟店業種コード
        entity.setMemberStoreCategoryCd(capsRequest.getMbrStoreTypeCode());
        // 加盟店会社コード
        entity.setMemberStoreCompanyCd(capsRequest.getMbrStoreCompCode());
        // 加盟店端末番号
        entity.setMemberStoreTerminalNo(capsRequest.getMbrStoreTermNo());
        // 加盟店番号
        entity.setMemberStoreNo(capsRequest.getMbrStoreNo());
        // ICカード関連データ長
        entity.setIcCreditCardRelatedSize(Integer.parseInt(capsRequest.getiCCardDataSize()));
        // ICカード関連データ
        entity.setIcCreditCardRelatedData(encryptIcCardInfo(capsRequest.getiCCardData()));
        // オリジナルデータエレメント
        entity.setOriginalDataElement(null);
        // 国内使用予約域－端末識別番号
        entity.setDomesticTerminalIdNo(CapsRequestBase.getTerminalIdNo(
            capsRequest.getLocalUsedResrvArea()));
        // カードネット拡張使用域－取消用元取引銀聯番号（C03）
        entity.setCardnetRevGinrenNo(null);
        // カードネット拡張使用域－取消用元取引銀聯処理日時（C04）
        entity.setCardnetRevGinrenProcDate(null);
        // カードネット拡張使用域－取消用元取引銀聯承認番号（C05）
        entity.setCardnetRevGinrenAuthNo(null);
        // レスポンスコード
        entity.setResponseCd(null);
        // アクションコード
        entity.setActionCd(
            DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.ACTIONCD),
                PaymentValidators.Credit2.ACTIONCD));
        // 取引金額（応答）
        entity.setDealAmountResponse(null);
        // システムトレースオーディットナンバ
        entity.setSystemsTraceAuditNumber(null);
        // 精査日
        entity.setCheckDay(null);
        // リトリーバルリファレンスナンバ
        entity.setRetrievalRefNumber(null);
        // 承認コード
        entity.setAuthorizationCd(null);
        // アクションコード（JCN）
        entity.setActionCdJcn(
            DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.ACTIONCD),
                PaymentValidators.Credit2.ACTIONCD));
        // 国内レスポンスコード
        entity.setDomesticResponseCd(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.DOMESTICRESPONSECD),
                PaymentValidators.Credit2.DOMESTICRESPONSECD));
        // オーソリ判定センターID
        entity.setAuthoriDecisionCenterId(null);
        // 個社使用予約域
        entity.setCompanyUseReserveArea(null);
        // 結果コード
        entity.setResultCd(null);
        // 予備（応答）
        entity.setReserveResponse(null);
        // 取引結果種別
        entity.setDealResultType(DealResultType.SUCCESS.getCode());
        // 加盟店名称
        entity.setMemberStoreName(getStoreEntity().getMemberStoreName());
        // 加盟店名称（カナ）
        entity.setMemberStoreNameKana(getStoreEntity().getMemberStoreNameKana());
        // 元取引対面取引履歴UID
        entity.setOriginalRealDealHistUid(null);
        // 所属ID
        entity.setDptId(getDepartmentEntity().getDepartmentId());
        // 店舗ID
        entity.setStoreId(getStoreEntity().getStoreId());
        // 端末ID
        entity.setTerminalId(getTerminalEntity().getTerminalId());
        // 端末処理通番
        entity.setTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        String cardNo = getSafePan(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.PAN));
        // カード番号（暗号化）
        entity.setCardNoEncryption(encryptPan(cardNo));
        // カード番号（マスク）
        entity.setCardNoMask(CardNoUtility.maskWithoutFirst6Last4(cardNo));
        // カード番号（下4桁）
        entity.setCardNoLast4digits(CardNoUtility.getLast4digits(cardNo));
        // 提携カードフラグ
        entity.setAffiliatedCardFlg(affFlg);
        // 管理画面表示フラグ
        entity.setOperationDisplayFlg(OperationDisplayFlg.OPERATIONDISPLAY.getCode());
        // レジクーポン発行フラグ
        entity.setCouponReportFlg(null);
        // レジクーポン企画番号1~10
        entity.setCouponPromotionNo1(null);
        entity.setCouponPromotionNo2(null);
        entity.setCouponPromotionNo3(null);
        entity.setCouponPromotionNo4(null);
        entity.setCouponPromotionNo5(null);
        entity.setCouponPromotionNo6(null);
        entity.setCouponPromotionNo7(null);
        entity.setCouponPromotionNo8(null);
        entity.setCouponPromotionNo9(null);
        entity.setCouponPromotionNo10(null);
        // 決済手段
        entity.setPaymentWayUid(getPaymentWay().getUid());
        // 決済種別
        entity.setPaymentTypeUid(getPaymentType().getUid());
        // 取引結果状態(処理中)
        entity.setDealResultStatusUid(DealResultStatus.OPERATING.getUid());
        // 売上ファイル状態(対象外)
        entity.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
        // 売上ファイル送信状態(対象外)
        entity.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
        // 支払区分
        entity.setCreditPaymentTypeUid(DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.PAYMODE),
            PaymentValidators.Credit2.PAYMODE));
        // 対面取引状態
        entity.setRealDealStatusUid(getRealDealStatus().getUid());
        // 取引種別
        entity.setDealTypeUid(getDealType().getUid());
        // 操作種別
        entity.setOperateTypeUid(getOperateType().getUid());
        // カード会社UID
        entity.setCreditCardCoEntity(creditCardCoEntity);
        // 提携カードUID
        entity.setAffiliatedCardEntity(affiliatedCardEntity);
        // 端末UID
        entity.setTerminalEntity(getTerminalEntity());
        // 所属選択肢名1
        entity.setDptSelectItemName1(getDptSelectItemName1());
        // 所属選択肢名2
        entity.setDptSelectItemName2(getDptSelectItemName2());
        // 店舗選択肢名1
        entity.setStoreSelectItemName1(getStoreSelectItemName1());
        // 店舗選択肢名2
        entity.setStoreSelectItemName2(getStoreSelectItemName2());
        // 端末選択肢名1
        entity.setTerminalSelectItemName1(getTerminalSelectItemName1());
        // 端末選択肢名2
        entity.setTerminalSelectItemName2(getTerminalSelectItemName2());
        // 対面取引UID
        entity.setRealDealUid(realDealEntity.getRealDealUid());
        // CAPS送信済フラグ
        entity.setCapsSentFlg(true);
        // 要求取消フラグ
        entity.setRevokeFlg(false);
        // IC対応端末区分
        if (creditTerminalEntity != null && creditTerminalEntity.getIcTerminalTypeUid() != null) {
            entity.setIcTerminalType(creditTerminalEntity.getIcTerminalTypeUid().toString());
        } else {
            entity.setIcTerminalType(null);
        }
        // 登録日時
        entity.setRegisteredDate(now);
        // 登録ユーザUID
        entity.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        entity.setModifiedDate(now);
        // 更新ユーザ
        entity.setModifyUserEntity(getClientCompanyUser());
        // 端末出力データ(※使わないですが、NOT NULL制限がありのため０Byte設定する)
        entity.setTerminalOutputData(ArrayUtils.toObject(new byte[0]));

        // 取引履歴の挿入
        dao.insert(entity);

        // nullで挿入した値を、
        // D-021で挿入した《対面取引履歴》.対面取引履歴UID　で更新する。
        realDealEntity.setLastOperationRealDealHistoryEntity(entity);
        // 取引の更新
        realDealDao.update(realDealEntity);


        // 通信履歴の出力（端末-GW間[応答]）、取引の更新のために保持する。
        setRealDealEntity(realDealEntity);

        // 通信履歴の出力（端末-GW間[応答]）、取引履歴の更新のために保持する。
        setRealDealHistoryEntity(entity);
    }

    /**
     * <p>
     * 取引履歴/取引の挿入。
     * (オーソリアドバイス(取引拒否(2nd)))
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequest 接続モジュールリクエスト
     * @param originalRealDealHistoryEntity 元取引履歴情報
     * @throws PaymentException 例外
     */
    protected void insertRealDealHistoryAndDealForAuthoryAdviceDealReject2nd(PaymentRequest paymentRequest,
        CapsRequestAuthoryAdvice capsRequest,
        RealDealHistoryEntity originalRealDealHistoryEntity) throws PaymentException {

        RealDealHistoryEntity entity = new RealDealHistoryEntity();
        RealDealHistoryDao dao = new RealDealHistoryDao(getTenantSession());

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        // 端末識別番号（TID）
        entity.setTerminalIdNoTid(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMINALID),
            PaymentValidators.Credit2.TERMINALID));
        // 端末送信時刻
        entity.setTerminalSendDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.TRADEDATE),
                PaymentValidators.Credit2.TRADEDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 取引金額（要求）
        entity.setDealAmountRequest(Integer.parseInt(capsRequest.getAmount()));
        // 有効期限
        entity.setExpirationDate(originalRealDealHistoryEntity.getExpirationDate());
        // POSデータコード
        entity.setPosDataCd(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSDATACODE),
            PaymentValidators.Credit2.POSDATACODE));
        // 国内使用予約域－端末処理通番
        entity.setDomesticTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // 国内使用予約域－税・その他
        entity.setDomesticTaxOther(null);
        // 国内使用予約域－承認番号
        entity.setDomesticAuthorizationNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.APPROVENO),
            PaymentValidators.Credit2.APPROVENO));
        // 国内使用予約域－伝票番号
        entity.setDomesticPaymentNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.SALENUM),
            PaymentValidators.Credit2.SALENUM_REAL));
        // 国内使用予約域－支払方法（分割回数）
        entity.setDomesticPayInstallmentCnt(null);
        // 国内使用予約域－支払方法（支払開始月）
        entity.setDomesticPayStartMonth(null);
        // 国内使用予約域－ボーナス回数
        entity.setDomesticBonusTimes(null);
        // 国内使用予約域－ボーナス月1
        entity.setDomesticBonusMonth1(null);
        // 国内使用予約域－ボーナス月2
        entity.setDomesticBonusMonth2(null);
        // 国内使用予約域－ボーナス月3
        entity.setDomesticBonusMonth3(null);
        // 国内使用予約域－ボーナス月4
        entity.setDomesticBonusMonth4(null);
        // 国内使用予約域－ボーナス月5
        entity.setDomesticBonusMonth5(null);
        // 国内使用予約域－ボーナス月6
        entity.setDomesticBonusMonth6(null);
        // 国内使用予約域－初回金額/分割金額1/ボーナス金額1
        entity.setDomesticAmount1(null);
        // 国内使用予約域－支払金額2/ボーナス金額2
        entity.setDomesticAmount2(null);
        // 国内使用予約域－支払金額3/ボーナス金額3
        entity.setDomesticAmount3(null);
        // 国内使用予約域－支払金額4/ボーナス金額4
        entity.setDomesticAmount4(null);
        // 国内使用予約域－支払金額5/ボーナス金額5
        entity.setDomesticAmount5(null);
        // 国内使用予約域－支払金額6/ボーナス金額6
        entity.setDomesticAmount6(null);
        // POSエントリーモード
        entity.setPosEntryMode(null);
        // オフ/オン区分
        entity.setOffOnType(null);
        // チップ・コンディションコード
        entity.setChipConditionCode(null);
        // ブランド識別
        entity.setBlandIdentification(null);
        // 強制オンライン
        entity.setForcedOnline(null);
        // 強制承認
        entity.setForcedApproval(null);
        // 処理レベル
        entity.setTransactionLevel(null);
        // 決済連動用ユニーク番号
        if (getClientCompanyEntity().isPaymentLinkUseFlg()) {
            entity.setPayLinkUniqueNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                PaymentValidators.Credit2.SETTLEMENTINTERLOCKINGUNIQUENO));
        }
        // POS番号
        entity.setPosNo(null);
        // POSレシート番号
        entity.setPosReceiptNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSRECEIPTNO),
            PaymentValidators.Credit2.POSRECEIPTNO));
        // 予備（要求）
        entity.setReserveRequest(null);
        // 業務コード
        entity.setBizCd(null);
        // 被仕向会社コード（加盟店契約会社コード）
        entity.setDstCoCdMemStoreCoCd(capsRequest.getIndcCompCode());
        // プロセシングコード
        entity.setProcessingCd(capsRequest.getProcessingCode());
        // 現地取引日時（取引日時）
        entity.setLocalDealDateDealDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE),
                PaymentValidators.Credit2.LOCALDEALDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 収集日
        entity.setCollectionDate(null);
        // 商品コード
        entity.setItemCd(capsRequest.getCmdtCode());
        // ファンクションコード
        entity.setFunctionCd(Integer.parseInt(capsRequest.getFunctionCode()));
        // 加盟店業種コード
        entity.setMemberStoreCategoryCd(capsRequest.getMbrStoreTypeCode());
        // 加盟店会社コード
        entity.setMemberStoreCompanyCd(capsRequest.getMbrStoreCompCode());
        // 加盟店端末番号
        entity.setMemberStoreTerminalNo(capsRequest.getMbrStoreTermNo());
        // 加盟店番号
        entity.setMemberStoreNo(capsRequest.getMbrStoreNo());
        // ICカード関連データ長
        entity.setIcCreditCardRelatedSize(Integer.parseInt(capsRequest.getiCCardDataSize()));
        // ICカード関連データ
        entity.setIcCreditCardRelatedData(encryptIcCardInfo(capsRequest.getiCCardData()));
        // オリジナルデータエレメント
        entity.setOriginalDataElement(null);
        // 国内使用予約域－端末識別番号
        entity.setDomesticTerminalIdNo(CapsRequestBase.getTerminalIdNo(
            capsRequest.getLocalUsedResrvArea()));
        // カードネット拡張使用域－取消用元取引銀聯番号（C03）
        entity.setCardnetRevGinrenNo(null);
        // カードネット拡張使用域－取消用元取引銀聯処理日時（C04）
        entity.setCardnetRevGinrenProcDate(null);
        // カードネット拡張使用域－取消用元取引銀聯承認番号（C05）
        entity.setCardnetRevGinrenAuthNo(null);
        // レスポンスコード
        entity.setResponseCd(null);
        // アクションコード
        entity.setActionCd(
            DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.ACTIONCD),
                PaymentValidators.Credit2.ACTIONCD));
        // 取引金額（応答）
        entity.setDealAmountResponse(null);
        // システムトレースオーディットナンバ
        entity.setSystemsTraceAuditNumber(null);
        // 精査日
        entity.setCheckDay(null);
        // リトリーバルリファレンスナンバ
        entity.setRetrievalRefNumber(null);
        // 承認コード
        entity.setAuthorizationCd(null);
        // アクションコード（JCN）
        Integer actionCdJcn = DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.ACTIONCD),
            PaymentValidators.Credit2.ACTIONCD);
        if (actionCdJcn == null) {
            entity.setActionCdJcn(100);
        } else {
            entity.setActionCdJcn(actionCdJcn);
        }
        // 国内レスポンスコード
        String domesticResponseCd = DBUtility.getSafeStringOfNull(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.DOMESTICRESPONSECD),
            PaymentValidators.Credit2.DOMESTICRESPONSECD);
        if (domesticResponseCd == null) {
            entity.setDomesticResponseCd(originalRealDealHistoryEntity.getDomesticResponseCd());
        } else {
            entity.setDomesticResponseCd(domesticResponseCd);
        }
        // オーソリ判定センターID
        entity.setAuthoriDecisionCenterId(null);
        // 個社使用予約域
        entity.setCompanyUseReserveArea(null);
        // 結果コード
        entity.setResultCd(null);
        // 予備（応答）
        entity.setReserveResponse(null);
        // 取引結果種別
        entity.setDealResultType(DealResultType.SUCCESS.getCode());
        // 加盟店名称
        entity.setMemberStoreName(getStoreEntity().getMemberStoreName());
        // 加盟店名称（カナ）
        entity.setMemberStoreNameKana(getStoreEntity().getMemberStoreNameKana());
        // 元取引対面取引履歴UID
        entity.setOriginalRealDealHistUid(originalRealDealHistoryEntity.getRealDealHistoryUid());
        // 所属ID
        entity.setDptId(getDepartmentEntity().getDepartmentId());
        // 店舗ID
        entity.setStoreId(getStoreEntity().getStoreId());
        // 端末ID
        entity.setTerminalId(getTerminalEntity().getTerminalId());
        // 端末処理通番
        entity.setTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // カード番号（暗号化）
        entity.setCardNoEncryption(originalRealDealHistoryEntity.getCardNoEncryption());
        // カード番号（マスク）
        entity.setCardNoMask(originalRealDealHistoryEntity.getCardNoMask());
        // カード番号（下4桁）
        entity.setCardNoLast4digits(originalRealDealHistoryEntity.getCardNoLast4digits());
        // 提携カードフラグ
        entity.setAffiliatedCardFlg(originalRealDealHistoryEntity.isAffiliatedCardFlg());
        // 管理画面表示フラグ
        entity.setOperationDisplayFlg(OperationDisplayFlg.OPERATIONDISPLAY.getCode());
        // レジクーポン発行フラグ
        entity.setCouponReportFlg(null);
        // レジクーポン企画番号1~10
        entity.setCouponPromotionNo1(null);
        entity.setCouponPromotionNo2(null);
        entity.setCouponPromotionNo3(null);
        entity.setCouponPromotionNo4(null);
        entity.setCouponPromotionNo5(null);
        entity.setCouponPromotionNo6(null);
        entity.setCouponPromotionNo7(null);
        entity.setCouponPromotionNo8(null);
        entity.setCouponPromotionNo9(null);
        entity.setCouponPromotionNo10(null);
        // 決済手段
        entity.setPaymentWayUid(getPaymentWay().getUid());
        // 決済種別
        entity.setPaymentTypeUid(getPaymentType().getUid());
        // 取引結果状態(処理中)
        entity.setDealResultStatusUid(DealResultStatus.OPERATING.getUid());
        // 売上ファイル状態(対象外)
        entity.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
        // 売上ファイル送信状態(対象外)
        entity.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
        // 支払区分
        entity.setCreditPaymentTypeUid(originalRealDealHistoryEntity.getCreditPaymentTypeUid());
        // 対面取引状態
        entity.setRealDealStatusUid(getRealDealStatus().getUid());
        // 取引種別
        entity.setDealTypeUid(getDealType().getUid());
        // 操作種別
        entity.setOperateTypeUid(getOperateType().getUid());
        // カード会社UID
        entity.setCreditCardCoEntity(originalRealDealHistoryEntity.getCreditCardCoEntity());
        // 提携カードUID
        entity.setAffiliatedCardEntity(originalRealDealHistoryEntity.getAffiliatedCardEntity());
        // 端末UID
        entity.setTerminalEntity(getTerminalEntity());
        // 所属選択肢名1
        entity.setDptSelectItemName1(getDptSelectItemName1());
        // 所属選択肢名2
        entity.setDptSelectItemName2(getDptSelectItemName2());
        // 店舗選択肢名1
        entity.setStoreSelectItemName1(getStoreSelectItemName1());
        // 店舗選択肢名2
        entity.setStoreSelectItemName2(getStoreSelectItemName2());
        // 端末選択肢名1
        entity.setTerminalSelectItemName1(getTerminalSelectItemName1());
        // 端末選択肢名2
        entity.setTerminalSelectItemName2(getTerminalSelectItemName2());
        // 対面取引UID
        entity.setRealDealUid(getOriginalRealDealHistoryEntity().getRealDealUid());
        // CAPS送信済フラグ
        entity.setCapsSentFlg(true);
        // 要求取消フラグ
        entity.setRevokeFlg(false);
        // IC対応端末区分
        if (creditTerminalEntity != null && creditTerminalEntity.getIcTerminalTypeUid() != null) {
            entity.setIcTerminalType(creditTerminalEntity.getIcTerminalTypeUid().toString());
        } else {
            entity.setIcTerminalType(null);
        }
        // 登録日時
        entity.setRegisteredDate(now);
        // 登録ユーザUID
        entity.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        entity.setModifiedDate(now);
        // 更新ユーザ
        entity.setModifyUserEntity(getClientCompanyUser());
        // 端末出力データ(※使わないですが、NOT NULL制限がありのため０Byte設定する)
        entity.setTerminalOutputData(ArrayUtils.toObject(new byte[0]));

        // 取引履歴の挿入
        dao.insert(entity);

        // 通信履歴の出力（端末-GW間[応答]）、取引履歴の更新のために保持する。
        setRealDealHistoryEntity(entity);

    }

    /**
     * <p>
     * 取引履歴の挿入。
     * (売上取消)
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param realDealHistoryEntity 更新データが格納されている対面取引履歴
     * @param capsSentFlg CAPS送信済フラグ
     * @param resultCd 結果コード
     * @throws PaymentException 例外
     */
    protected void insertRealDealHistoryForCancel(PaymentRequest paymentRequest,
        CapsRequestAuthory capsRequestAuthory,
        RealDealHistoryEntity realDealHistoryEntity,
        Boolean capsSentFlg,
        String resultCd) throws PaymentException {

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();
        RealDealHistoryEntity entity = new RealDealHistoryEntity();
        RealDealHistoryDao dao = new RealDealHistoryDao(getTenantSession());

        // 端末識別番号（TID）
        entity.setTerminalIdNoTid(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMINALID),
            PaymentValidators.Credit2.TERMINALID));
        // 端末送信時刻
        entity.setTerminalSendDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.TRADEDATE),
                PaymentValidators.Credit2.TRADEDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 取引金額（要求）(マイナス売上)
        entity.setDealAmountRequest(-(Integer.parseInt(capsRequestAuthory.getAmount())));
        // 有効期限
        entity.setExpirationDate(capsRequestAuthory.getExpirationDate());
        // POSデータコード
        entity.setPosDataCd(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSDATACODE),
            PaymentValidators.Credit2.POSDATACODE));
        // 国内使用予約域－端末処理通番
        entity.setDomesticTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // 国内使用予約域－税・その他
        entity.setDomesticTaxOther(null);
        // 国内使用予約域－承認番号
        entity.setDomesticAuthorizationNo(null);
        // 国内使用予約域－伝票番号
        entity.setDomesticPaymentNo(DBUtility.getSafeStringOfNull(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.SALENUM),
            PaymentValidators.Credit2.SALENUM_REAL));
        // 国内使用予約域－支払方法（分割回数）
        entity.setDomesticPayInstallmentCnt(realDealHistoryEntity.getDomesticPayInstallmentCnt());
        // 国内使用予約域－支払方法（支払開始月）
        entity.setDomesticPayStartMonth(null);
        // 国内使用予約域－ボーナス回数
        entity.setDomesticBonusTimes(null);
        // 国内使用予約域－ボーナス月1
        entity.setDomesticBonusMonth1(null);
        // 国内使用予約域－ボーナス月2
        entity.setDomesticBonusMonth2(null);
        // 国内使用予約域－ボーナス月3
        entity.setDomesticBonusMonth3(null);
        // 国内使用予約域－ボーナス月4
        entity.setDomesticBonusMonth4(null);
        // 国内使用予約域－ボーナス月5
        entity.setDomesticBonusMonth5(null);
        // 国内使用予約域－ボーナス月6
        entity.setDomesticBonusMonth6(null);
        // 国内使用予約域－初回金額/分割金額1/ボーナス金額1
        entity.setDomesticAmount1(null);
        // 国内使用予約域－支払金額2/ボーナス金額2
        entity.setDomesticAmount2(null);
        // 国内使用予約域－支払金額3/ボーナス金額3
        entity.setDomesticAmount3(null);
        // 国内使用予約域－支払金額4/ボーナス金額4
        entity.setDomesticAmount4(null);
        // 国内使用予約域－支払金額5/ボーナス金額5
        entity.setDomesticAmount5(null);
        // 国内使用予約域－支払金額6/ボーナス金額6
        entity.setDomesticAmount6(null);
        // 決済連動用ユニーク番号
        if (getClientCompanyEntity().isPaymentLinkUseFlg()) {
            entity.setPayLinkUniqueNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                PaymentValidators.Credit2.SETTLEMENTINTERLOCKINGUNIQUENO));
        }
        // POS番号
        entity.setPosNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSNO),
            PaymentValidators.Credit2.POSNO));
        // POSレシート番号
        entity.setPosReceiptNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSRECEIPTNO),
            PaymentValidators.Credit2.POSRECEIPTNO));
        // 予備（要求）
        entity.setReserveRequest(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.OTHER),
            PaymentValidators.Credit2.OTHER));
        // 業務コード
        entity.setBizCd(null);
        // 被仕向会社コード（加盟店契約会社コード）
        entity.setDstCoCdMemStoreCoCd(capsRequestAuthory.getIndcCompCode());
        // プロセシングコード
        entity.setProcessingCd(capsRequestAuthory.getProcessingCode());
        // 現地取引日時（取引日時）
        entity.setLocalDealDateDealDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE),
                PaymentValidators.Credit2.LOCALDEALDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 収集日
        entity.setCollectionDate(null);
        // 商品コード
        entity.setItemCd(capsRequestAuthory.getCmdtCode());
        // ファンクションコード
        entity.setFunctionCd(Integer.parseInt(capsRequestAuthory.getFunctionCode()));
        // 加盟店業種コード
        entity.setMemberStoreCategoryCd(capsRequestAuthory.getMbrStoreTypeCode());
        // 加盟店会社コード
        entity.setMemberStoreCompanyCd(capsRequestAuthory.getMbrStoreCompCode());
        // 加盟店端末番号
        entity.setMemberStoreTerminalNo(capsRequestAuthory.getMbrStoreTermNo());
        // 加盟店番号
        entity.setMemberStoreNo(capsRequestAuthory.getMbrStoreNo());
        // オリジナルデータエレメント
        entity.setOriginalDataElement(null);
        // ICカード関連データ長とICカード関連データ
        entity.setIcCreditCardRelatedSize(null);
        entity.setIcCreditCardRelatedData(null);
        // 国内使用予約域－端末識別番号
        entity.setDomesticTerminalIdNo(CapsRequestBase.getTerminalIdNo(
            capsRequestAuthory.getLocalUsedResrvArea()));
        // カードネット拡張使用域－取消用元取引銀聯番号（C03）
        entity.setCardnetRevGinrenNo(null);
        // カードネット拡張使用域－取消用元取引銀聯処理日時（C04）
        entity.setCardnetRevGinrenProcDate(null);
        // カードネット拡張使用域－取消用元取引銀聯承認番号（C05）
        entity.setCardnetRevGinrenAuthNo(null);
        // レスポンスコード
        entity.setResponseCd(null);
        // アクションコード
        entity.setActionCd(null);
        // 取引金額（応答）
        entity.setDealAmountResponse(null);
        // システムトレースオーディットナンバ
        entity.setSystemsTraceAuditNumber(null);
        // 精査日
        entity.setCheckDay(null);
        // リトリーバルリファレンスナンバ
        entity.setRetrievalRefNumber(null);
        // 承認コード
        entity.setAuthorizationCd(null);
        // アクションコード（JCN）
        entity.setActionCdJcn(null);
        // 国内レスポンスコード
        entity.setDomesticResponseCd(null);
        // オーソリ判定センターID
        entity.setAuthoriDecisionCenterId(null);
        // 個社使用予約域
        entity.setCompanyUseReserveArea(null);
        // 結果コード
        entity.setResultCd(resultCd);
        // 予備（応答）
        entity.setReserveResponse(null);
        // 取引結果種別
        entity.setDealResultType(DealResultType.SUCCESS.getCode());
        // 加盟店名称
        entity.setMemberStoreName(getStoreEntity().getMemberStoreName());
        // 加盟店名称（カナ）
        entity.setMemberStoreNameKana(getStoreEntity().getMemberStoreNameKana());
        // 元取引対面取引履歴UID
        entity.setOriginalRealDealHistUid(getOriginalRealDealHistoryEntity().getRealDealHistoryUid());
        // 所属ID
        entity.setDptId(getDepartmentEntity().getDepartmentId());
        // 店舗ID
        entity.setStoreId(getStoreEntity().getStoreId());
        // 端末ID
        entity.setTerminalId(getTerminalEntity().getTerminalId());
        // 端末処理通番
        entity.setTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // カード番号（暗号化）
        entity.setCardNoEncryption(realDealHistoryEntity.getCardNoEncryption());
        // カード番号（マスク）
        entity.setCardNoMask(realDealHistoryEntity.getCardNoMask());
        // カード番号（下4桁）
        entity.setCardNoLast4digits(realDealHistoryEntity.getCardNoLast4digits());
        // 提携カードフラグ
        entity.setAffiliatedCardFlg(realDealHistoryEntity.isAffiliatedCardFlg());
        // 管理画面表示フラグ
        entity.setOperationDisplayFlg(OperationDisplayFlg.OPERATIONDISPLAY.getCode());
        // レジクーポン発行フラグ
        entity.setCouponReportFlg(null);
        // レジクーポン企画番号1~10
        entity.setCouponPromotionNo1(null);
        entity.setCouponPromotionNo2(null);
        entity.setCouponPromotionNo3(null);
        entity.setCouponPromotionNo4(null);
        entity.setCouponPromotionNo5(null);
        entity.setCouponPromotionNo6(null);
        entity.setCouponPromotionNo7(null);
        entity.setCouponPromotionNo8(null);
        entity.setCouponPromotionNo9(null);
        entity.setCouponPromotionNo10(null);
        // 所属選択肢名1
        entity.setDptSelectItemName1(getDptSelectItemName1());
        // 所属選択肢名2
        entity.setDptSelectItemName2(getDptSelectItemName2());
        // 店舗選択肢名1
        entity.setStoreSelectItemName1(getStoreSelectItemName1());
        // 店舗選択肢名2
        entity.setStoreSelectItemName2(getStoreSelectItemName2());
        // 端末選択肢名1
        entity.setTerminalSelectItemName1(getTerminalSelectItemName1());
        // 端末選択肢名2
        entity.setTerminalSelectItemName2(getTerminalSelectItemName2());
        // 決済手段
        entity.setPaymentWayUid(getPaymentWay().getUid());
        // 決済種別
        entity.setPaymentTypeUid(getPaymentType().getUid());
        // 取引結果状態(処理中)
        entity.setDealResultStatusUid(DealResultStatus.OPERATING.getUid());
        // 売上ファイル状態(対象外)
        entity.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
        // 売上ファイル送信状態(対象外)
        entity.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
        // 支払区分
        entity.setCreditPaymentTypeUid(realDealHistoryEntity.getCreditPaymentTypeUid());
        // 対面取引状態
        entity.setRealDealStatusUid(getRealDealStatus().getUid());
        // 取引種別
        entity.setDealTypeUid(getDealType().getUid());
        // 操作種別
        entity.setOperateTypeUid(getOperateType().getUid());
        // カード会社UID
        entity.setCreditCardCoEntity(realDealHistoryEntity.getCreditCardCoEntity());
        // 提携カードUID
        entity.setAffiliatedCardEntity(realDealHistoryEntity.getAffiliatedCardEntity());
        // 端末UID
        entity.setTerminalEntity(getTerminalEntity());

        // POSエントリーモード
        entity.setPosEntryMode(null);
        // オフ/オン区分
        entity.setOffOnType(null);
        // チップ・コンディションコード
        entity.setChipConditionCode(null);
        // ブランド識別
        entity.setBlandIdentification(null);
        // 強制オンライン
        entity.setForcedOnline(null);
        // 強制承認
        entity.setForcedApproval(null);
        // 処理レベル
        entity.setTransactionLevel(null);

        // 対面取引UID
        entity.setRealDealUid(getOriginalRealDealHistoryEntity().getRealDealUid());
        // CAPS送信済フラグ
        entity.setCapsSentFlg(capsSentFlg);
        // 要求取消フラグ
        entity.setRevokeFlg(false);
        // IC対応端末区分
        entity.setIcTerminalType(null);

        // 登録日時
        entity.setRegisteredDate(now);
        // 登録ユーザUID
        entity.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        entity.setModifiedDate(now);
        // 更新ユーザ
        entity.setModifyUserEntity(getClientCompanyUser());
        // 端末出力データ(※使わないですが、NOT NULL制限がありのため０Byte設定する)
        entity.setTerminalOutputData(ArrayUtils.toObject(new byte[0]));

        // 取引履歴の挿入
        dao.insert(entity);

        // 通信履歴の出力（端末-GW間[応答]）、取引履歴の更新のために保持する。
        setRealDealHistoryEntity(entity);

    }

    /**
     * <p>
     * 取引履歴への挿入。 マイナス売上を実行するための返品用の取引履歴登録。
     * (売上取消)
     * (※元取引の売上ファイル送信状態が「処理済」の場合)
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param realDealHistoryEntity 元取引情報または元取引に紐付くオーソリアドバイスの取引情報
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException Exception
     */
    protected void insertRealDealHistoryForMinusSales(PaymentRequest paymentRequest,
        RealDealHistoryEntity realDealHistoryEntity,
        PaymentResponse paymentResponse) throws PaymentException {

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();
        RealDealHistoryEntity entity = new RealDealHistoryEntity();
        RealDealHistoryDao dao = new RealDealHistoryDao(getTenantSession());

        // 端末識別番号（TID）
        entity.setTerminalIdNoTid(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMINALID),
            PaymentValidators.Credit2.TERMINALID));
        // 端末送信時刻
        entity.setTerminalSendDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.TRADEDATE),
                PaymentValidators.Credit2.TRADEDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 取引金額（要求）  元取引の{対面取引履歴.取引金額(要求)}を設定。
        entity.setDealAmountRequest(-realDealHistoryEntity.getDealAmountRequest());
        // 有効期限
        entity.setExpirationDate(realDealHistoryEntity.getExpirationDate());
        // POSデータコード
        entity.setPosDataCd(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSDATACODE),
            PaymentValidators.Credit2.POSDATACODE));
        // 国内使用予約域－端末処理通番
        entity.setDomesticTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // 国内使用予約域－税・その他
        entity.setDomesticTaxOther(null);
        // 国内使用予約域－承認番号
        entity.setDomesticAuthorizationNo(null);
        // 国内使用予約域－伝票番号
        entity.setDomesticPaymentNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.SALENUM),
            PaymentValidators.Credit2.SALENUM_REAL));
        // 国内使用予約域－支払方法（分割回数）
        entity.setDomesticPayInstallmentCnt(realDealHistoryEntity.getDomesticPayInstallmentCnt());
        // 国内使用予約域－支払方法（支払開始月）
        entity.setDomesticPayStartMonth(null);
        // 決済連動用ユニーク番号
        if (getClientCompanyEntity().isPaymentLinkUseFlg()) {
            entity.setPayLinkUniqueNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                PaymentValidators.Credit2.SETTLEMENTINTERLOCKINGUNIQUENO));
        }
        // POS番号
        entity.setPosNo(null);
        // POSレシート番号
        entity.setPosReceiptNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.POSRECEIPTNO),
            PaymentValidators.Credit2.POSRECEIPTNO));
        // 予備（要求）
        entity.setReserveRequest(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.OTHER),
            PaymentValidators.Credit2.OTHER));
        // 業務コード
        entity.setBizCd(null);
        // 被仕向会社コード（加盟店契約会社コード）
        entity.setDstCoCdMemStoreCoCd(realDealHistoryEntity.getDstCoCdMemStoreCoCd());
        // プロセシングコード
        entity.setProcessingCd(null);
        // 現地取引日時（取引日時）
        entity.setLocalDealDateDealDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.LOCALDEALDATE),
                PaymentValidators.Credit2.LOCALDEALDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 収集日
        entity.setCollectionDate(null);
        // 商品コード
        entity.setItemCd(realDealHistoryEntity.getItemCd());
        // ファンクションコード
        entity.setFunctionCd(null);
        // 加盟店業種コード
        entity.setMemberStoreCategoryCd(realDealHistoryEntity.getMemberStoreCategoryCd());
        // 加盟店会社コード
        entity.setMemberStoreCompanyCd(realDealHistoryEntity.getMemberStoreCompanyCd());
        // 加盟店端末番号
        entity.setMemberStoreTerminalNo(null);
        // 加盟店番号
        entity.setMemberStoreNo(realDealHistoryEntity.getMemberStoreNo());
        // ICカード関連データ長
        entity.setIcCreditCardRelatedSize(null);
        // ICカード関連データ
        entity.setIcCreditCardRelatedData(null);
        // オリジナルデータエレメント
        entity.setOriginalDataElement(null);
        // 国内使用予約域－端末識別番号
        entity.setDomesticTerminalIdNo(getDNPCenterCode() + getCreditTerminalEntity().getCompanyTerminalId());
        // カードネット拡張使用域－取消用元取引銀聯番号（C03）
        entity.setCardnetRevGinrenNo(null);
        // カードネット拡張使用域－取消用元取引銀聯処理日時（C04）
        entity.setCardnetRevGinrenProcDate(null);
        // カードネット拡張使用域－取消用元取引銀聯承認番号（C05）
        entity.setCardnetRevGinrenAuthNo(null);
        // レスポンスコード
        entity.setResponseCd(null);
        // アクションコード
        entity.setActionCd(null);
        // 取引金額（応答）  元取引の{対面取引履歴.取引金額(応答)}を設定。
        entity.setDealAmountResponse(realDealHistoryEntity.getDealAmountResponse());
        // システムトレースオーディットナンバ
        entity.setSystemsTraceAuditNumber(null);
        // 精査日
        entity.setCheckDay(null);
        // リトリーバルリファレンスナンバ
        entity.setRetrievalRefNumber(null);
        // 承認コード
        entity.setAuthorizationCd(null);
        // アクションコード（JCN）
        entity.setActionCdJcn(null);
        // 国内レスポンスコード
        entity.setDomesticResponseCd(null);
        // オーソリ判定センターID
        entity.setAuthoriDecisionCenterId(null);
        // 個社使用予約域
        entity.setCompanyUseReserveArea(null);
        // 結果コード
        entity.setResultCd(
            paymentResponse.getValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE));
        // 予備（応答）
        entity.setReserveResponse(null);
        // 取引結果種別
        entity.setDealResultType(DealResultType.SUCCESS.getCode());
        // 加盟店名称
        entity.setMemberStoreName(getStoreEntity().getMemberStoreName());
        // 加盟店名称（カナ）
        entity.setMemberStoreNameKana(getStoreEntity().getMemberStoreNameKana());
        // 元取引対面取引履歴UID
        entity.setOriginalRealDealHistUid(getOriginalRealDealHistoryEntity().getRealDealHistoryUid());
        // 所属ID
        entity.setDptId(getDepartmentEntity().getDepartmentId());
        // 店舗ID
        entity.setStoreId(getStoreEntity().getStoreId());
        // 端末ID
        entity.setTerminalId(getTerminalEntity().getTerminalId());
        // 端末処理通番
        entity.setTerminalSerialNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // カード番号（暗号化）
        entity.setCardNoEncryption(realDealHistoryEntity.getCardNoEncryption());
        // カード番号（マスク）
        entity.setCardNoMask(realDealHistoryEntity.getCardNoMask());
        // カード番号（下4桁）
        entity.setCardNoLast4digits(realDealHistoryEntity.getCardNoLast4digits());
        // 提携カードフラグ
        entity.setAffiliatedCardFlg(realDealHistoryEntity.isAffiliatedCardFlg());
        // 管理画面表示フラグ
        entity.setOperationDisplayFlg(OperationDisplayFlg.OPERATIONDISPLAY.getCode());
        // レジクーポン企画番号1~10
        entity.setCouponPromotionNo1(null);
        entity.setCouponPromotionNo2(null);
        entity.setCouponPromotionNo3(null);
        entity.setCouponPromotionNo4(null);
        entity.setCouponPromotionNo5(null);
        entity.setCouponPromotionNo6(null);
        entity.setCouponPromotionNo7(null);
        entity.setCouponPromotionNo8(null);
        entity.setCouponPromotionNo9(null);
        entity.setCouponPromotionNo10(null);
        // 所属選択肢名1
        entity.setDptSelectItemName1(getDptSelectItemName1());
        // 所属選択肢名2
        entity.setDptSelectItemName2(getDptSelectItemName2());
        // 店舗選択肢名1
        entity.setStoreSelectItemName1(getStoreSelectItemName1());
        // 店舗選択肢名2
        entity.setStoreSelectItemName2(getStoreSelectItemName2());
        // 端末選択肢名1
        entity.setTerminalSelectItemName1(getTerminalSelectItemName1());
        // 端末選択肢名2
        entity.setTerminalSelectItemName2(getTerminalSelectItemName2());
        // 決済手段
        entity.setPaymentWayUid(getPaymentWay().getUid());
        // 決済種別
        entity.setPaymentTypeUid(getPaymentType().getUid());
        // 取引結果状態(成功)
        entity.setDealResultStatusUid(DealResultStatus.SUCCESS.getUid());
        // 売上ファイル状態(処理前)
        entity.setCapFileStatusUid(CapFileStatus.OPERATING_BEFORE.getUid());
        // 売上ファイル送信状態(取消処理前)
        entity.setCapFileExportStatusUid(CapFileExportStatus.CANCEL_OPERATION_BEFORE.getUid());
        // 支払区分
        entity.setCreditPaymentTypeUid(realDealHistoryEntity.getCreditPaymentTypeUid());
        // 対面取引状態
        entity.setRealDealStatusUid(getRealDealStatus().getUid());
        // 取引種別
        entity.setDealTypeUid(getDealType().getUid());
        // 操作種別
        entity.setOperateTypeUid(getOperateType().getUid());
        // カード会社UID
        entity.setCreditCardCoEntity(realDealHistoryEntity.getCreditCardCoEntity());
        // 提携カードUID
        entity.setAffiliatedCardEntity(realDealHistoryEntity.getAffiliatedCardEntity());
        // 端末UID
        entity.setTerminalEntity(getTerminalEntity());

        // 国内使用予約域－ボーナス回数
        entity.setDomesticBonusTimes(null);
        // 国内使用予約域－ボーナス月1
        entity.setDomesticBonusMonth1(null);
        // 国内使用予約域－ボーナス月2
        entity.setDomesticBonusMonth2(null);
        // 国内使用予約域－ボーナス月3
        entity.setDomesticBonusMonth3(null);
        // 国内使用予約域－ボーナス月4
        entity.setDomesticBonusMonth4(null);
        // 国内使用予約域－ボーナス月5
        entity.setDomesticBonusMonth5(null);
        // 国内使用予約域－ボーナス月6
        entity.setDomesticBonusMonth6(null);
        // 国内使用予約域－初回金額/分割金額1/ボーナス金額1
        entity.setDomesticAmount1(null);
        // 国内使用予約域－支払金額2/ボーナス金額2
        entity.setDomesticAmount2(null);
        // 国内使用予約域－支払金額3/ボーナス金額3
        entity.setDomesticAmount3(null);
        // 国内使用予約域－支払金額4/ボーナス金額4
        entity.setDomesticAmount4(null);
        // 国内使用予約域－支払金額5/ボーナス金額5
        entity.setDomesticAmount5(null);
        // 国内使用予約域－支払金額6/ボーナス金額6
        entity.setDomesticAmount6(null);
        // POSエントリーモード
        entity.setPosEntryMode(null);
        // オフ/オン区分
        entity.setOffOnType(null);
        // チップ・コンディションコード
        entity.setChipConditionCode(null);
        // ブランド識別
        entity.setBlandIdentification(null);
        // 強制オンライン
        entity.setForcedOnline(null);
        // 強制承認
        entity.setForcedApproval(null);
        // 処理レベル
        entity.setTransactionLevel(null);
        // 対面取引UID
        entity.setRealDealUid(getOriginalRealDealHistoryEntity().getRealDealUid());
        // CAPS送信済フラグ
        entity.setCapsSentFlg(false);
        // 要求取消フラグ
        entity.setRevokeFlg(false);
        // IC対応端末区分
        entity.setIcTerminalType(null);

        // 登録日時
        entity.setRegisteredDate(now);
        // 登録ユーザUID
        entity.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        entity.setModifiedDate(now);
        // 更新ユーザ
        entity.setModifyUserEntity(getClientCompanyUser());
        // 端末出力データ(※使わないですが、NOT NULL制限がありのため０Byte設定する)
        entity.setTerminalOutputData(ArrayUtils.toObject(new byte[0]));

        try {
            // 取引履歴の挿入
            dao.insert(entity);
        } catch (ConstraintViolationException ce) {
            if (PaymentConst.Common.ERR_CD_DUPLICATE_KEY_VALUE.equals(ce.getSQLState())) {
                // 一意制約エラーの場合。
                throw new PaymentException(getInsettDealHistoryUniqueConstraintErrorCode(),
                    ce);
            } else {
                throw ce;
            }
        }

        // 通信履歴の出力（端末-GW間[応答]）用のため、保持する。
        setRealDealHistoryEntity(entity);

    }

    /**
     * <p>
     * 元取引の取引履歴の更新。
     * (売上取消)
     * </p>
     */
    protected void updateOriginalRealDealHistory() {

        RealDealHistoryEntity realDealHistoryEntity = null;

        if (getOriginalRealDealHistoryEntity().getOperateTypeUid()
            == OperateType.CREDIT_AUTHORI_IC_AUTH_REQUEST.getUid()) {

            realDealHistoryEntity = getAuthoryAdviceRealDealHistoryEntity();

            setAuthoryAdviceRealDealHistoryEntity(updateOriginalRealDealHistory(realDealHistoryEntity));
        } else {

            realDealHistoryEntity = getOriginalRealDealHistoryEntity();

            setOriginalRealDealHistoryEntity(updateOriginalRealDealHistory(realDealHistoryEntity));
        }

    }

    /**
     * <p>
     * 元取引の取引履歴の更新。
     * (売上取消)
     * </p>
     *
     * @param realDealHistoryEntity 元取引情報または元取引に紐付くオーソリアドバイスの取引情報
     * @return 更新後の、元取引情報または元取引に紐付くオーソリアドバイスの取引情報
     */
    protected RealDealHistoryEntity updateOriginalRealDealHistory(RealDealHistoryEntity realDealHistoryEntity) {

        RealDealHistoryDao dao = new RealDealHistoryDao(getTenantSession());

        // 元取引の取引履歴への更新

        Integer capFileStatusUid = realDealHistoryEntity.getCapFileStatusUid();
        if (capFileStatusUid != null && capFileStatusUid == CapFileStatus.OPERATING_BEFORE.getUid()) {
            // ※更新する取引履歴の売上ファイル状態が、「処理前」の場合のみ属性の更新を行う。
            // 売上ファイル状態(対象外)
            realDealHistoryEntity.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
        }

        Integer capFileExportStatusUid = realDealHistoryEntity.getCapFileExportStatusUid();
        if (capFileExportStatusUid != null) {
            if (capFileExportStatusUid == CapFileExportStatus.OPERATING_BEFORE.getUid()
                || capFileExportStatusUid == CapFileExportStatus.CANCEL_OPERATION_BEFORE.getUid()) {
                // ※更新する取引履歴の売上ファイル送信状態が、「処理前」「取消処理前」の場合のみ属性の更新を行う。
                // 売上ファイル送信状態(対象外)
                realDealHistoryEntity.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
            }
        }
        // 更新日時
        realDealHistoryEntity.setModifiedDate(DateUtility.getCurrentDate());
        // 更新ユーザ
        realDealHistoryEntity.setModifyUserEntity(getClientCompanyUser());

        dao.update(realDealHistoryEntity);

        return realDealHistoryEntity;
    }

    /**
     * <p>
     * 決済共通レスポンス情報（商品コード）の設定（返品、承認後売上）。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setPaymentResponseCmdCodeCommon(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {

        // 商品コード (決済共通リクエスト)
        if (StringUtils.isEmpty(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS))) {
            // 決済共通リクエストに当項目がない場合はデフォルト商品コードを設定する。
            paymentResponse.putValue(PaymentResponse.Keys.Credit.CMDTCODE,
                getCreditTerminalEntity().getDefaultItemCd());
        }
    }

    /**
     * <p>
     * 取引履歴/取引の更新(トランザクション)。
     * (オーソリ（IC認証要求）、オーソリアドバイス（取引承認）、オーソリ売上、売上取消、売上（ギャザリング）、取消（ギャザリング）)
     * </p>
     *
     * @param resultCd 結果コード
     * @param dealResultType 取引結果種別
     * @param dealResultStatus 取引結果状態
     * @param capFileStatus 売上ファイル状態
     * @param capFileExportStatus 売上ファイル送信状態
     * @param capsResponseBase 接続モジュールレスポンス
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 例外
     */
    protected void updateRealDealHistoryCapFileStatusExcludedPrivate(String resultCd,
        DealResultType dealResultType,
        DealResultStatus dealResultStatus,
        CapFileStatus capFileStatus,
        CapFileExportStatus capFileExportStatus,
        CapsResponseBase capsResponseBase,
        PaymentResponse paymentResponse) throws PaymentException {

        try {
            // トランザクションの開始
            beginTenantTransaction();

            // 対面取引操作の物理ロックのため《対面取引》を参照する
            getLockRealDeal();

            // 取引履歴更新
            updateRealDealHistoryCapFileStatusExcludedPrivateMain(resultCd,
                dealResultType,
                dealResultStatus,
                capFileStatus,
                capFileExportStatus,
                capsResponseBase,
                paymentResponse);

            // 対面取引がロック済みの場合、ロックフラグを解除する。
            updateUnLockRealDeal(getRealDealEntity(), getRealDealHistoryEntity());

            // コミット
            commitTenantTransaction();
        } finally {
            rollbackTenantTransaction();
        }

    }

    /**
     * <p>
     * 取引履歴の更新。
     * (オーソリ（IC認証要求）、オーソリ売上、売上（ギャザリング）、取消（ギャザリング）)
     * </p>
     *
     * @param resultCd 結果コード
     * @param dealResultType 取引結果種別
     * @param dealResultStatus 取引結果状態
     * @param capFileStatus 売上ファイル状態
     * @param capFileExportStatus 売上ファイル送信状態
     * @param capsResponseBase 接続モジュールレスポンス
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 例外
     */
    private void updateRealDealHistoryCapFileStatusExcludedPrivateMain(String resultCd,
        DealResultType dealResultType,
        DealResultStatus dealResultStatus,
        CapFileStatus capFileStatus,
        CapFileExportStatus capFileExportStatus,
        CapsResponseBase capsResponseBase,
        PaymentResponse paymentResponse) throws PaymentException {

        // 現在日時取得
        Date now = DateUtility.getCurrentDate();

        RealDealHistoryEntity entity = getRealDealHistoryEntity();
        if (entity == null) {
            // エラー発生時等、取引履歴が存在しない場合は更新処理を行わない
            return;
        }

        RealDealHistoryDao dao = new RealDealHistoryDao(getTenantSession());

        // 接続モジュールレスポンス
        if (capsResponseBase != null) {
            // 業務コード
            if (StringUtils.isNotEmpty(capsResponseBase.getBusinessCode())) {
                entity.setBizCd(Integer.parseInt(capsResponseBase.getBusinessCode()));
            }
            // レスポンスコード
            entity.setResponseCd(capsResponseBase.getResponseCode());
            // アクションコード
            //if (StringUtils.isNotEmpty(capsResponseBase.getActionCode())) {
            // 20160608 NT
            if (StringUtils.isNotBlank(capsResponseBase.getActionCode())) {
                entity.setActionCd(Integer.parseInt(capsResponseBase.getActionCode()));
            }
            // 取引金額（応答）
            if (StringUtils.isNotEmpty(capsResponseBase.getAmount())) {
                entity.setDealAmountResponse(Integer.parseInt(capsResponseBase.getAmount()));
            }
            // システムトレースオーディトナンバ
            entity.setSystemsTraceAuditNumber(capsResponseBase.getSta());
            // 精査日
            entity.setCheckDay(capsResponseBase.getScrtDate());
            // リトリーバルリファレンスナンバ
            entity.setRetrievalRefNumber(capsResponseBase.getRtRefNo());
            // 承認コード
            entity.setAuthorizationCd(capsResponseBase.getApproveCode());
            // アクションコード（JCN）
            if (StringUtils.isNotEmpty(capsResponseBase.getActionCodeJcn())) {
                entity.setActionCdJcn(Integer.parseInt(capsResponseBase.getActionCodeJcn()));
            }
            // 国内レスポンスコード
            entity.setDomesticResponseCd(capsResponseBase.getLocalRespCode());
            // オーソリ判定センターID
            entity.setAuthoriDecisionCenterId(capsResponseBase.getAuthJudgeCenterID());
            // 個社使用予約域
            entity.setCompanyUseReserveArea(capsResponseBase.getComUsedResrvArea());
            // 予備（応答）
            entity.setReserveResponse(null);
            // 端末出力データ
            entity.setTerminalOutputData(
                ArrayUtils.toObject(decodeHexByte(capsResponseBase.getTermOutputData())));
        }

        // 結果コード
        entity.setResultCd(resultCd);

        // レジクーポン発行フラグ
        String couponFlag = paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONFLAG);
        if (PaymentConst.Common.FLG_ON.equals(couponFlag)) {
            // フラグON値の時true
            entity.setCouponReportFlg(true);
        } else if (PaymentConst.Common.FLG_OFF.equals(couponFlag)) {
            // フラグOFF値の時false
            entity.setCouponReportFlg(false);
        } // どちらでもなければnull

        // レジクーポン企画番号1~10
        entity.setCouponPromotionNo1(paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONNO1));
        entity.setCouponPromotionNo2(paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONNO2));
        entity.setCouponPromotionNo3(paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONNO3));
        entity.setCouponPromotionNo4(paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONNO4));
        entity.setCouponPromotionNo5(paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONNO5));
        entity.setCouponPromotionNo6(paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONNO6));
        entity.setCouponPromotionNo7(paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONNO7));
        entity.setCouponPromotionNo8(paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONNO8));
        entity.setCouponPromotionNo9(paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONNO9));
        entity.setCouponPromotionNo10(paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONNO10));

        // 取引結果種別
        entity.setDealResultType(dealResultType.getCode());
        // 取引結果状態
        entity.setDealResultStatusUid(dealResultStatus.getUid());
        // 売上ファイル状態
        entity.setCapFileStatusUid(capFileStatus.getUid());
        // 売上ファイル送信状態
        entity.setCapFileExportStatusUid(capFileExportStatus.getUid());

        // 更新日時
        entity.setModifiedDate(now);
        // 更新ユーザ
        entity.setModifyUserEntity(getClientCompanyUser());

        // 取引履歴の更新
        dao.update(entity);

        // 通信履歴の出力（端末-GW間[応答]）のため保持する。
        setRealDealHistoryEntity(entity);

    }

    /**
     * <p>
     * 取引履歴/取引の更新(トランザクション)。
     * (オーソリアドバイス(取引拒否(1st))、オーソリアドバイス(取引拒否(2nd)))
     * </p>
     *
     * @param resultCd 結果コード
     * @param dealResultType 取引結果種別
     * @param dealResultStatus 取引結果状態
     * @param capFileStatus 売上ファイル状態
     * @param capFileExportStatus 売上ファイル送信状態
     * @param capsResponseBase 接続モジュールレスポンス
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 例外
     */
    protected void updateRealDealHistoryCapFileStatusAdvice(String resultCd,
        DealResultType dealResultType,
        DealResultStatus dealResultStatus,
        CapFileStatus capFileStatus,
        CapFileExportStatus capFileExportStatus,
        CapsResponseBase capsResponseBase,
        PaymentResponse paymentResponse) throws PaymentException {

        try {
            // トランザクションの開始
            beginTenantTransaction();

            // 対面取引操作の物理ロックのため《対面取引》を参照する
            getLockRealDeal();

            // 取引履歴更新
            updateRealDealHistoryCapFileStatusExcludedPrivateMain(resultCd,
                dealResultType,
                dealResultStatus,
                capFileStatus,
                capFileExportStatus,
                capsResponseBase,
                paymentResponse);

            // 対面取引の取引結果更新
            updateRealDealAdvice(getRealDealEntity(), getRealDealHistoryEntity());

            // コミット
            commitTenantTransaction();
        } finally {
            rollbackTenantTransaction();
        }

    }

    /**
     * <p>
     * 通信履歴の出力（GW間-外部サービス送受信）の挿入(エラー)。
     * </p>
     *
     * @param capsRequest 決済共通リクエスト
     * @param capsResponse CAPS銀聯売上リクエスト
     * @return 処理結果
     * @throws PaymentException Exception 決済サービス例外
     */
    protected boolean safeInsertServiceCommErrorHis(CapsRequestBase capsRequest,
        CapsResponseBase capsResponse) throws PaymentException {

        boolean isSuccess = true;

        // 結果コード
        if (capsResponse == null || !capsResponse.isSuccess()) {
            logger.info("通信履歴の出力（GW間-外部サービス送受信）: commId=" + getCommId());
            try {
                // 通信履歴の出力（GW間-外部サービス送受信）
                PaymentLogicCreditCommons.insertServiceCommErrorHis(capsRequest,
                    capsResponse,
                    getCommId(),
                    getClientCompanyUser(),
                    getCommonRequestHistoryEntity(),
                    getTenantSession());
            } catch (HibernateException e) {
                logger.log(getDbErrorCd(), e);
                isSuccess = false;
            }
        }

        return isSuccess;

    }

    /**
     * <p>
     * カード会社情報を取得する。
     * </p>
     *
     * @param cardNo カード番号
     * @param terminalId 端末ID
     * @param ginrenFlg 銀聯フラグ
     * @param kid KID
     * @return CreditCardCoEntity カード会社
     * @throws PaymentException Exception
     */
    protected CreditCardCoEntity getCreditCardCoEntityInfo(String cardNo,
        String terminalId, boolean ginrenFlg, String kid) throws PaymentException {

        CreditCardCoEntity creditCardCoEntity = null;

        if (StringUtils.isNotEmpty(kid)) {
            // 仕向け先判定（KIDによるカード会社振り分け）
            creditCardCoEntity =
                PaymentLogicCreditCommons.dispachCardCompanyByKid(
                    kid,
                    terminalId,
                    true,
                    false,
                    getCommonSession());
        } else {
            // 仕向け先判定（BINレンジによるカード会社振り分け）
            creditCardCoEntity =
                PaymentLogicCreditCommons.dispachCardCompany(cardNo,
                    terminalId,
                    true,
                    ginrenFlg,
                    getCommonSession());
        }

        return creditCardCoEntity;
    }

    /**
     * <p>
     * 提携カード情報を取得する。
     * </p>
     *
     * @param indcCompCode 加盟店契約会社コード
     * @param cardNo カード番号
     * @param payMode 支払区分
     * @param terminalId 端末ID
     * @param ginrenFlg 銀聯フラグ
     * @param kid KID
     * @param creditCardCoEntity カード会社情報
     * @return AffiliatedCardEntity 提携カード
     * @throws PaymentException Exception
     */
    protected AffiliatedCardEntity getAffiliatedCardEntityInfo(String indcCompCode,
        String cardNo,
        String payMode,
        String terminalId,
        boolean ginrenFlg,
        String kid,
        CreditCardCoEntity creditCardCoEntity) throws PaymentException {

        Map<String, Object> allianceMap = null;
        if (StringUtils.isNotEmpty(kid)) {
            // 提携先判定（KIDによる提携カード判定）
            allianceMap =
                PaymentLogicCreditCommons.allianceDecisionByKid(
                    payMode,
                    terminalId,
                    ginrenFlg,
                    creditCardCoEntity,
                    getCommonSession());
        } else {
            // 提携先判定（BINレンジによる提携カード判定）
            allianceMap =
                PaymentLogicCreditCommons.allianceDecision(indcCompCode,
                    cardNo,
                    payMode,
                    terminalId,
                    ginrenFlg,
                    getCommonSession());
        }

        return (AffiliatedCardEntity) allianceMap.get(PaymentLogicCreditCommons.AFFILIATED_CARD_KEY);
    }

    /**
     * <p>
     * 提携先判定を行い加盟店番号を取得する。
     * </p>
     *
     * @param indcCompCode 加盟店契約会社コード
     * @param cardNo カード番号
     * @param payMode 支払区分
     * @param terminalId 端末ID
     * @param ginrenFlg 銀聯フラグ
     * @param kid KID
     * @param creditCardCoEntity カード会社情報
     * @return 加盟店番号
     * @throws PaymentException Exception
     */
    protected String getMbrStoreNo(String indcCompCode,
        String cardNo,
        String payMode,
        String terminalId,
        boolean ginrenFlg,
        String kid,
        CreditCardCoEntity creditCardCoEntity) throws PaymentException {

        Map<String, Object> allianceMap = null;

        if (StringUtils.isNotEmpty(kid)) {
            // 提携先判定（KIDによる提携カード判定）
            allianceMap =
            PaymentLogicCreditCommons.allianceDecisionByKid(
                payMode,
                terminalId,
                ginrenFlg,
                creditCardCoEntity,
                getCommonSession());
        } else {
            // 提携先判定（BINレンジによる提携カード判定）
            allianceMap =
                PaymentLogicCreditCommons.allianceDecision(indcCompCode,
                    cardNo,
                    payMode,
                    terminalId,
                    ginrenFlg,
                    getCommonSession());
        }

        return (String) allianceMap.get(PaymentLogicCreditCommons.MEMBER_STORE_CARD_KEY);
    }

    /**
     * <p>
     * 提携カードフラグを取得する。
     * </p>
     *
     * @param affiliatedCardEntity 提携カード
     * @return bool 提携カードフラグ
     * @throws PaymentException Exception
     */
    protected boolean isAffCardFlagInfo(AffiliatedCardEntity affiliatedCardEntity)
        throws PaymentException {

        // 提携カード情報と提携カードフラグの設定
        if (affiliatedCardEntity == null) {
            return false;
        }
        return true;
    }

    /**
     * <p>[支払方法]がボーナス併用、分割かどうか。</p>
     *
     * @param payModeValue 支払区分
     * @return true:支払区分が「31、61」、false:支払区分がそれ以外
     */
    protected boolean isPayModeInstallment(int payModeValue) {
        if ((CreditPaymentType.BONUS_COMB.getUid() == payModeValue)
            || (CreditPaymentType.INSTALLMENT.getUid() == payModeValue)
            ) {
            return true;
        }
        return false;
    }

    /**
     * PAN暗号化キーで暗号化。
     *
     * @param val 値
     * @return 暗号化した値
     */
    protected String encryptPan(String val) {

        if (!PaymentValidators.NOT_EMPTY.validate(val)) {
            return val;
        }

        // 暗号化
        EncryptUtility encryptUtility =
            new EncryptUtility(getCommonSession(), getClientCompanyUid());
        return encryptUtility.encryptPan(val);
    }

    /**
     * ICカード情報暗号化キーで暗号化。
     *
     * @param val 値
     * @return 暗号化した値
     * @throws PaymentException 例外
     */
    protected Byte[] encryptIcCardInfo(String val) throws PaymentException {

        // HEX文字列をバイナリに戻す
        byte[] icCardInfoBytes = decodeHexByte(val);

        // バイナリを暗号化
        EncryptUtility encryptUtility =
            new EncryptUtility(getCommonSession(), getClientCompanyUid());
        return ArrayUtils.toObject(encryptUtility.encryptIcCardInfo(icCardInfoBytes).getDataByte());
    }

    /**
     * <p>
     * 暗号化されたカード番号を復号化。
     * </p>
     *
     * @param encryPan 暗号化されたカード番号
     * @return 復号化されたカード番号
     */
    protected String decryptPan(String encryPan) {

        // 暗号化されたデータを復号化
        return getDecryptUtility().decryptPan(encryPan);
    }

    /**
     * <p>
     * 復号化ユーティリティクラス取得。
     * </p>
     *
     * @return 復号化ユーティリティクラス
     */
    protected DecryptUtility getDecryptUtility() {
        if (decryptUtility == null) {
            decryptUtility =
                new DecryptUtility(getCommonSession(), getClientCompanyUid());
        }
        return decryptUtility;
    }

    /**<p>カード番号をDBに登録可能な値に変換する。</p>
     *
     * @param pan カード番号
     * @return カード番号
     */
    protected String getSafePan(String pan) {
        String sPan = DBUtility.getSafeStringOfNull(pan, PaymentValidators.Credit2.PAN_REAL);
        return sPan;
    }

    /**
     * <p>
     * センターＩＤをapplication.propertiesファイルから取得する。
     * </p>
     *
     * @return センターＩＤ
     */
    protected String getCenterCode() {

        // センターＩＤをapplication.propertiesファイルから取得する
        ApplicationProperty appProperty =
            ApplicationConfig.getApplicationProperty();
        // センターコードをapplication.propertiesファイルから取得する
        return appProperty.getStringValue(ApplicationProperty.PSSGW_CORE_CAPS_PARAM_DEST_CENTER_ID);
    }

    /**
     * <p>
     * 宛先センターＩＤをapplication.propertiesファイルから取得する。
     * </p>
     *
     * @return 宛先センターＩＤ
     */
    protected String getDNPCenterCode() {

        // 宛先センターＩＤをapplication.propertiesファイルから取得する
        ApplicationProperty appProperty =
            ApplicationConfig.getApplicationProperty();
        // 宛先センターコードをapplication.propertiesファイルから取得する
        return appProperty.getStringValue(ApplicationProperty.PSSGW_CORE_CAPS_PARAM_FROM_CENTER_CODE);
    }

    /**
     * <p>
     * 通信ID.
     * </p>
     *
     * @return 通信ID
     */
    protected long getCommId() {
        return this.commId;
    }

    /**
     * クレジット端末エンティティを取得する。
     *
     * @return クレジット端末エンティティ
     */
    protected CreditTerminalEntity getCreditTerminalEntity() {
        return this.creditTerminalEntity;
    }

    /**
     * クレジット端末エンティティを設定する。
     *
     * @param creditTerminalEntity クレジット端末エンティティ
     */
    protected void setCreditTerminalEntity(CreditTerminalEntity creditTerminalEntity) {
        this.creditTerminalEntity = creditTerminalEntity;
    }

    /**
     * 端末エンティティを取得する。
     *
     * @return 端末エンティティ
     */
    protected TerminalEntity getTerminalEntity() {
        return this.terminalEntity;
    }

    /**
     * 端末エンティティを設定する。
     *
     * @param terminalEntity 端末エンティティ
     */
    protected void setTerminalEntity(TerminalEntity terminalEntity) {
        this.terminalEntity = terminalEntity;
    }

    /**
     * 店舗エンティティを取得する。
     *
     * @return 店舗エンティティ
     */
    protected StoreEntity getStoreEntity() {
        return this.storeEntity;
    }

    /**
     * 店舗エンティティを設定する。
     *
     * @param storeEntity 店舗エンティティ
     */
    protected void setStoreEntity(StoreEntity storeEntity) {
        this.storeEntity = storeEntity;
    }

    /**
     * 所属エンティティを取得する。
     *
     * @return 所属エンティティ
     */
    protected DepartmentEntity getDepartmentEntity() {
        return this.departmentEntity;
    }

    /**
     * 所属エンティティを設定する。
     *
     * @param departmentEntity 所属エンティティ
     */
    protected void setDepartmentEntity(DepartmentEntity departmentEntity) {
        this.departmentEntity = departmentEntity;
    }

    /**
     * 契約企業エンティティを取得する。
     *
     * @return 契約企業エンティティ
     */
    protected ClientCompanyEntity getClientCompanyEntity() {
        return this.clientCompanyEntity;
    }

    /**
     * 契約企業エンティティを設定する。
     *
     * @param clientCompanyEntity 契約企業エンティティ
     */
    protected void setClientCompanyEntity(ClientCompanyEntity clientCompanyEntity) {
        this.clientCompanyEntity = clientCompanyEntity;
    }

    /**
     * 所属選択肢名1を取得します。
     *
     * @return 所属選択肢名1
     */
    public String getDptSelectItemName1() {
        return dptSelectItemName1;
    }

    /**
     * 所属選択肢名1を設定します。
     *
     * @param dptSelectItemName1 所属選択肢名1
     */
    public void setDptSelectItemName1(String dptSelectItemName1) {
        this.dptSelectItemName1 = dptSelectItemName1;
    }

    /**
     * 所属選択肢名2を取得します。
     *
     * @return 所属選択肢名2
     */
    public String getDptSelectItemName2() {
        return dptSelectItemName2;
    }

    /**
     * 所属選択肢名2を設定します。
     *
     * @param dptSelectItemName2 所属選択肢名2
     */
    public void setDptSelectItemName2(String dptSelectItemName2) {
        this.dptSelectItemName2 = dptSelectItemName2;
    }

    /**
     * 店舗選択肢名1を取得します。
     *
     * @return 店舗選択肢名1
     */
    public String getStoreSelectItemName1() {
        return storeSelectItemName1;
    }

    /**
     * 店舗選択肢名1を設定します。
     *
     * @param storeSelectItemName1 店舗選択肢名1
     */
    public void setStoreSelectItemName1(String storeSelectItemName1) {
        this.storeSelectItemName1 = storeSelectItemName1;
    }

    /**
     * 店舗選択肢名2を取得します。
     *
     * @return 店舗選択肢名2
     */
    public String getStoreSelectItemName2() {
        return storeSelectItemName2;
    }

    /**
     * 店舗選択肢名2を設定します。
     *
     * @param storeSelectItemName2 店舗選択肢名2
     */
    public void setStoreSelectItemName2(String storeSelectItemName2) {
        this.storeSelectItemName2 = storeSelectItemName2;
    }

    /**
     * 端末選択肢名1を取得します。
     *
     * @return 端末選択肢名1
     */
    public String getTerminalSelectItemName1() {
        return terminalSelectItemName1;
    }

    /**
     * 端末選択肢名1を設定します。
     *
     * @param terminalSelectItemName1 端末選択肢名1
     */
    public void setTerminalSelectItemName1(String terminalSelectItemName1) {
        this.terminalSelectItemName1 = terminalSelectItemName1;
    }

    /**
     * 端末選択肢名2を取得します。
     *
     * @return 端末選択肢名2
     */
    public String getTerminalSelectItemName2() {
        return terminalSelectItemName2;
    }

    /**
     * 端末選択肢名2を設定します。
     *
     * @param terminalSelectItemName2 端末選択肢名2
     */
    public void setTerminalSelectItemName2(String terminalSelectItemName2) {
        this.terminalSelectItemName2 = terminalSelectItemName2;
    }

    /**
     * 決済リクエスト通信履歴エンティティを取得する。
     *
     * @return 共通リクエスト通信履歴
     */
    protected CommonRequestHistoryEntity getCommonRequestHistoryEntity() {
        return this.commonRequestHistoryEntity;
    }

    /**
     * 共通リクエスト通信履歴エンティティを設定する。
     *
     * @param commonRequestHistoryEntity 共通リクエスト通信履歴
     */
    protected void setCommonRequestHistoryEntity(CommonRequestHistoryEntity commonRequestHistoryEntity) {
        this.commonRequestHistoryEntity = commonRequestHistoryEntity;
    }

    /**
     * 対面取引履歴エンティティを取得する。
     *
     * @return 対面取引履歴エンティティ
     */
    protected RealDealHistoryEntity getRealDealHistoryEntity() {
        return this.realDealHistoryEntity;
    }

    /**
     * 対面取引エンティティを取得する。
     *
     * @return 対面取引エンティティ
     */
    protected RealDealEntity getRealDealEntity() {
        return this.realDealEntity;
    }

    /**
     * 対面取引履歴エンティティを設定する。
     *
     * @param realDealHistoryEntity 対面取引履歴エンティティ
     */
    protected void setRealDealHistoryEntity(RealDealHistoryEntity realDealHistoryEntity) {
        this.realDealHistoryEntity = realDealHistoryEntity;
    }

    /**
     * 対面取引エンティティを設定する。
     *
     * @param realDealEntity 対面取引エンティティ
     */
    protected void setRealDealEntity(RealDealEntity realDealEntity) {
        this.realDealEntity = realDealEntity;
    }

    /**
     * 元対面取引履歴エンティティを取得する。
     *
     * @return 元対面取引履歴エンティティ
     */
    protected RealDealHistoryEntity getOriginalRealDealHistoryEntity() {
        return this.originalRealDealHistoryEntity;
    }

    /**
     * 元対面取引履歴エンティティを設定する。
     *
     * @param originalRealDealHistoryEntity 元対面取引履歴エンティティ
     */
    protected void setOriginalRealDealHistoryEntity(RealDealHistoryEntity originalRealDealHistoryEntity) {
        this.originalRealDealHistoryEntity = originalRealDealHistoryEntity;
    }

    /**
     * 元々対面取引履歴エンティティを取得する。
     *
     * @return 元々対面取引履歴エンティティ
     */
    protected RealDealHistoryEntity getCancelOriginalRealDealHistoryEntity() {
        return this.cancelOriginalRealDealHistoryEntity;
    }

    /**
     * 元々対面取引履歴エンティティを設定する。
     *
     * @param cancelOriginalRealDealHistoryEntity 元々対面取引履歴エンティティ
     */
    protected void setCancelOriginalRealDealHistoryEntity(RealDealHistoryEntity
        cancelOriginalRealDealHistoryEntity) {
        this.cancelOriginalRealDealHistoryEntity = cancelOriginalRealDealHistoryEntity;
    }

    /**
     * オーソリアドバイスの対面取引履歴エンティティを取得する(売上取消、要求取消)。
     *
     * @return 元対面取引履歴エンティティ
     */
    protected RealDealHistoryEntity getAuthoryAdviceRealDealHistoryEntity() {
        return this.authoryAdviceRealDealHistoryEntity;
    }

    /**
     * オーソリアドバイスの対面取引履歴エンティティを設定する(売上取消、要求取消)。
     *
     * @param authoryAdviceRealDealHistoryEntity オーソリアドバイスの対面取引履歴エンティティ
     */
    protected void setAuthoryAdviceRealDealHistoryEntity(RealDealHistoryEntity authoryAdviceRealDealHistoryEntity) {
        this.authoryAdviceRealDealHistoryEntity = authoryAdviceRealDealHistoryEntity;
    }

    /**
     * <p>
     * 対面取引の物理ロック問合せ。
     * </p>
     *
     * @throws PaymentException Exception
     */
    protected void getLockRealDeal() throws PaymentException {

        if (getRealDealEntity() == null) {
            // エラー発生時等、取引が存在しない場合は更新処理を行わない
            return;
        }

        RealDealDao realDealDao =
            new RealDealDao(getTenantSession());
        RealDealEntity entity = realDealDao.getAndLock(RealDealEntity.class, getRealDealEntity().getRealDealUid());

        // 通信履歴の出力（端末-GW間[応答]）、取引履歴の更新のために保持する。
        setRealDealEntity(entity);
    }

    /**
     * <p>元取引の操作種別が「オーソリ(IC認証要求)」、「オーソリ売上」または「承認後売上」で、
     * 売上ファイル送信状態が「処理済」の処理。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     * @param realDealHistoryEntity 元取引情報または元取引に紐付くオーソリアドバイスの取引情報
     * @throws PaymentException 決済サービスエラー
     */
    protected void executeFileStatusOperateAfter(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse,
        RealDealHistoryEntity realDealHistoryEntity) throws PaymentException {

        // 決済共通レスポンスの結果コード(正常終了)
        paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
            PaymentErrorCode.SUCCESS);

        try {
            // トランザクションの開始
            beginTenantTransaction();

            // 対面取引情報を取得（物理ロック）
            RealDealDao realDealDao = new RealDealDao(getTenantSession());
            RealDealEntity realDealEntity = getAndLockRealDeal(realDealDao, realDealHistoryEntity.getRealDealUid());

            // 売上ファイル送信状態が「処理後」の場合
            // マイナス売上用の取引履歴を挿入
            insertRealDealHistoryForMinusSales(paymentRequest,
                realDealHistoryEntity,
                paymentResponse);

            // 対面取引の最終操作・対面取引履歴UID を更新
            updateLockRealDeal(realDealDao, realDealEntity, null, getRealDealHistoryEntity());

            updateUnLockRealDeal(getRealDealEntity(), getRealDealHistoryEntity());

            // コミット
            commitTenantTransaction();

            // 決済共通レスポンス設定(接続モジュールリクエスト)
            setResponseBeforeCallingExternalForCancel(paymentResponse);

        } finally {
            rollbackTenantTransaction(); // コミットされてなければロールバックする
        }
    }

    /**
     * <p>16進数(HEX)-byte配列変換。 </p>
     *
     * @param hexString 16進数(HEX)
     * @return byte配列
     * @throws PaymentException 変換に失敗
     */
    protected byte[] decodeHexByte(String hexString) throws PaymentException {
        try {
            return StringFormatter.decodeHexByte(hexString);
        } catch (DecoderException e) {
            // 変換に失敗した場合
            // 後続取引ができなくなるため、システムエラーとする。
            throw new PaymentException(e);
        }
    }

    /**<p>
     * 登録日時が要求取消可能時間内であるかのチェック。
     * </p>
    *
     * @param registeredDate 登録日時
     * @param errCode 登録日時が要求取消可能時間内でない場合に例外に設定するエラーコード
     * @throws PaymentException 決済サービス例外
    */
    protected void checkRegisteredDate(Date registeredDate, String errCode) throws PaymentException {
        // 要求取消可能時間
        ApplicationProperty appProperty =
            ApplicationConfig.getApplicationProperty();
        int hour =
            appProperty.getIntValue(ApplicationProperty.PSSGW_CORE_CREDIT_REQUEST_CANCEL_TIME);

        Date cancellableDate = DateUtility.addDateTime(new Date(System.currentTimeMillis()),
            -hour, 0, 0);

        //《対面取引履歴》.(SYS)登録日時　< 現在日時 - 要求取消可能時間
        if (0 < cancellableDate.compareTo(registeredDate)) {
            throw new PaymentException(errCode);
        }

    }

    /**<p>
     * 元取引が最終操作であるかチェック。
     * </p>
     *
     * @param realDealHistoryUid 対面取引UID
     * @param lastOperationRealDealHistoryEntity 最終操作対面取引Entity
     * @param errCode エラーコード
     * @throws PaymentException 決済サービス例外
     */
    protected void checkLastOpeRealDeal(long realDealHistoryUid,
        RealDealHistoryEntity lastOperationRealDealHistoryEntity,
        String errCode) throws PaymentException {

        if (lastOperationRealDealHistoryEntity != null) {

            long lastRealDealHistoryUid  = lastOperationRealDealHistoryEntity.getRealDealHistoryUid();
            // 最終成功操作UIDと同一であるか
            if (realDealHistoryUid == lastRealDealHistoryUid) {
                return;
            }
        }

        throw new PaymentException(errCode);
    }
}
