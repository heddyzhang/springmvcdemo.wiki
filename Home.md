package jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.impl;

import java.io.UnsupportedEncodingException;
import java.net.URLEncoder;
import java.util.Date;
import java.util.List;
import java.util.Map;

import jp.co.dnp.pssgw.payment.core.db.dao.tenant.CenterDealDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.CenterDealHistoryDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.CommonRequestHistoryDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.HoldingCardDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.KeepCardDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.WebDealDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.WebDealHistoryDao;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditCardCoEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.CenterDealEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.CenterDealHistoryEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.CommonRequestHistoryEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.HoldingCardEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.KeepCardEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.WebDealEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.WebDealHistoryEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.hibernate.SequenceAccessorUtils;
import jp.co.dnp.pssgw.payment.core.setting.ApplicationConfig;
import jp.co.dnp.pssgw.payment.core.setting.ApplicationProperty;
import jp.co.dnp.pssgw.payment.core.util.CardNoUtility;
import jp.co.dnp.pssgw.payment.core.util.DBUtility;
import jp.co.dnp.pssgw.payment.core.util.DateUtility;
import jp.co.dnp.pssgw.payment.core.util.formatter.StringFormatter;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentConst;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentValidators;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CapFileExportStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CapFileStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CardStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CenterDealStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CenterDealType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CreditPaymentType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.DealOperationType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.DealResultStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.DealType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.OperateType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentWay;
import jp.co.dnp.pssgw.payment.gw.constants.enums.Sequence;
import jp.co.dnp.pssgw.payment.gw.constants.enums.WebDealResultStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.WebDealStatus;
import jp.co.dnp.pssgw.payment.gw.logger.PaymentLogger;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.PaymentLogicCreditCommons;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.util.CertificationCode;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestAuthory;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsResponseAuthory;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.mpi.MpiClient;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.mpi.exception.MpiClientException;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.mpi.exception.MpiClientTimeoutException;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.mpi.params.MpiRequestEnrollVerify;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.mpi.params.MpiResponseEnrollVerify;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.mpi.params.ResultConverter;

import org.apache.commons.codec.binary.Base64;
import org.apache.commons.lang.StringUtils;
import org.hibernate.HibernateException;
import org.hibernate.exception.ConstraintViolationException;

/**
 * <p>
 * クレジット決済 3-D登録確認ロジック（MPI実装）。
 * </p>
 *
 * @author d317450
 */
public final class PaymentLogicCreditTdsEnrollVerifyMpiImpl extends
        PaymentLogicCreditAuthCommonCapsImpl {

    private static final String FIRST_DATE = "01";

    /** ロガー. */
    private PaymentLogger logger = PaymentLogger.getLogger(getClass());

    private String pan = "";
    private String cardExpiryMonth = "";
    private String cardExpiryYear = "";
    private String recvCoCd = "";
    private String membStoreNo = "";

    private String tdsErrorCode = PaymentErrorCode.Credit.OL_SUCCESS;
    private String tdsEciType = "";

    private KeepCardEntity keepCardEntity;
    private WebDealEntity webDealEntity;
    private WebDealHistoryEntity webDealHistoryEntity;
    private MpiResponseEnrollVerify mpiResponseEnrollVerify;
    private CreditCardCoEntity creditCoEntity;
    private String tdsInstallCount;

    /**
     * 保持カード登録判定フラグ.
     */
    private boolean addCardFlg = false;

    /**<p>コンストラクタ。</p>
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicCreditTdsEnrollVerifyMpiImpl(DatabaseSession databaseSession) {
        super(databaseSession);
    }

    @Override
    protected String getDbErrorCd() {
        return PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_DB_ERROR;
    }

    @Override
    protected String getSystemErrorCd() {
        return PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_SYSTEM_ERROR;
    }

    @Override
    protected void initPaymentResponseEmpty(PaymentResponse paymentResponse) {
        // 決済共通レスポンスに空文字を設定
        // OrderLine互換で、「項目名=」のみ返却する必要がある。
        // 店舗ID
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_SHOPID, StringUtils.EMPTY);
        // 受注番号
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_ORDERID, StringUtils.EMPTY);
        // 取引証明コード
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_IDENT, StringUtils.EMPTY);
        // 伝票番号
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_SALENUM, StringUtils.EMPTY);
        // 注文番号
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_LIDM, StringUtils.EMPTY);
        // 承認番号
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_CANAPPCOD, StringUtils.EMPTY);
        // 加盟店契約会社コード
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_RECVCOCODE, StringUtils.EMPTY);
        // 支払区分
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_PAYMODE, StringUtils.EMPTY);
        // 分割回数
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_INSTALLCOUNT, StringUtils.EMPTY);
        // 3-D ECI
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_3D_ECI, StringUtils.EMPTY);
        // ACSHTML
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_ACSHTML, StringUtils.EMPTY);
        // 新エラーコード
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_ERRORID, StringUtils.EMPTY);
    }


    @Override
    protected void executeLogic(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) throws PaymentException {
        try {
            // お預かりカード使用有無設定
            if (getWebStoreSettingEntity().isKeepCardUseFlg()) {
                initPaymentResponseEmptyForCardInfo(paymentResponse);
            }
            // EX接続の許可チェック
            checkEXTdsEnrollVerify(paymentRequest);
            // 受注番号の入力チェック
            hasProhibitedOrderIdPrefix(paymentRequest);
            // 取引認証（カード認証）
            CertificationCode certificationCode = new CertificationCode(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.SHOPID));
            authTdsEnrollVerify(paymentRequest, certificationCode);
            // 決済共通レスポンス情報（取引証明コード）の設定
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_IDENT,
                certificationCode.getIdent(paymentRequest.getValue(PaymentRequest.Keys.Credit.ORDERID)));
            // 取引可能チェック
            isRightDealStateToGo(paymentRequest);
            // カード情報の入力チェック
            checkKeepCard(paymentRequest, paymentResponse);
            // 取引情報のロックと状態チェック
            findOrAddDeal(paymentRequest);
            boolean checkOperationPossible = false;
            // 与信が実行されたかどうか
            boolean authFlag = false;
            CapsResponseAuthory capsResponseAuthory = null;
            try {
                try {
                    // 次操作実行可能チェック
                    checkOperationPossible(webDealEntity);
                    checkOperationPossible = true;
                    // 取引実行（3-D登録確認）
                    dealMainTdsEnrollVerify(paymentRequest);
                    // 取引結果の記録
                    setSuccessDealResult(paymentRequest);
                } catch (PaymentException pe) {
                    logger.log(pe.getErrorCode(), pe);
                    // 取引結果の記録（エラー）
                    setFailDealResult(paymentRequest,
                        checkOperationPossible,
                        pe.getErrorCode());
                    throw pe;
                } catch (HibernateException he) {
                    logger.log(getDbErrorCd(), he);
                    // 取引結果の記録（エラー）
                    String errorCd = PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_DB_ERROR;
                    setFailDealResult(paymentRequest,
                        checkOperationPossible,
                        errorCd);
                    throw new PaymentException(errorCd, he);
                } catch (Throwable t) {
                    logger.log(getSystemErrorCd(), t);
                    // 取引結果の記録（エラー）
                    String errorCd = getSystemErrorCd();
                    setFailDealResult(paymentRequest,
                        checkOperationPossible,
                        errorCd);
                    throw new PaymentException(errorCd, t);
                }


                // 実行閾値
                String authExe = paymentRequest.getValue(PaymentRequest.Keys.Credit.AUTHEXE);

                // 3Dセキュア与信実行閾値の入力値が6で、電文上ECIが6の場合、3Dセキュア与信実行閾値の入力値が7で、電文上ECIが6、7の場合、
                // 与信APIを実行する。
                if ((PaymentConst.Credit.AUTHEXE_ECI_06.equals(authExe)
                    && tdsEciType.equals(MpiResponseEnrollVerify.ECI_SUCCESS_ATTEMPT_06))
                    || (PaymentConst.Credit.AUTHEXE_ECI06_07.equals(authExe)
                        && (tdsEciType.equals(MpiResponseEnrollVerify.ECI_SUCCESS_ATTEMPT_06)
                        || tdsEciType.equals(MpiResponseEnrollVerify.ECI_NON)))) {

                    setEciType(tdsEciType);

                    // 与信実行
                    capsResponseAuthory = execDirectAuth(paymentRequest,
                        paymentResponse,
                        keepCardEntity,
                        mpiResponseEnrollVerify,
                        getCommId(),
                        PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_WARNING_COUNT_ERROR,
                        PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_UNAVAILABLE_COUNT_ERROR);
                    authFlag = true;

                    // 共通リクエスト通信履歴更新
                    updateCommonRequestHistoryWeb(getCommonRequestHistoryEntity());
                }

                // システム登録済みのカードを利用する場合、お預かりカードを更新する
                if (getWebStoreSettingEntity().isKeepCardUseFlg()
                    && PaymentValidators.NOT_EMPTY.validate(
                        paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID))) {
                    updateKeepCard(keepCardEntity);
                }
            } finally {
                // レジクーポン情報の設定
                appendCouponResponse(paymentRequest, paymentResponse, pan);
            }
            // 決済共通レスポンス情報（取引結果）の設定
            setPaymentResponse(paymentRequest, paymentResponse, capsResponseAuthory, authFlag);
        } catch (HibernateException he) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_DB_ERROR, he);
        }
    }

    @Override
    protected void initPaymentResponse(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {
        // 決済共通レスポンス情報（必須項目）の設定
        // 店舗ID
        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.SHOPID))) {
            setPaymentResponse(paymentResponse,
                PaymentResponse.Keys.Credit.WEB_SHOPID,
                paymentRequest.getValue(PaymentRequest.Keys.Credit.SHOPID));
        }
        // 受注番号
        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.ORDERID))) {
            setPaymentResponse(paymentResponse,
                PaymentResponse.Keys.Credit.WEB_ORDERID,
                paymentRequest.getValue(PaymentRequest.Keys.Credit.ORDERID));
        }
    }

    @Override
    protected void validateParam(PaymentRequest paymentRequest) throws PaymentException {

        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.CV))) {
            // セキュリティコードの桁数が範囲外、属性が想定外である場合
            if (!PaymentValidators.Credit.CV.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.CV))) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE06001);
            }
        }

        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO))) {
            // 決済連動用ユニーク番号の桁数が範囲外である場合
            if (!PaymentValidators.Credit.SETTLEMENTINTERLOCKINGUNIQUENO.validateLength(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO))) {
                throw new PaymentException(
                    PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_REQUEST_SETTLEMENTINTERLOCKINGUNIQUENO_LENGTH);
            }
            // 決済連動用ユニーク番号の属性が想定外である場合
            if (!PaymentValidators.Credit.SETTLEMENTINTERLOCKINGUNIQUENO.validate(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO))) {
                throw new PaymentException(
                    PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_REQUEST_SETTLEMENTINTERLOCKINGUNIQUENO_TYPE);
            }
        }

        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO))) {
            // POSレシート番号の桁数が範囲外である場合
            if (!PaymentValidators.Credit.POSRECEIPTNO.validateLength(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO))) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_REQUEST_POSRECEIPTNO_LENGTH);
            }
            // POSレシート番号の属性が想定外である場合
            if (!PaymentValidators.Credit.POSRECEIPTNO.validate(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO))) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_REQUEST_POSRECEIPTNO_TYPE);
            }
        }
    }

    /**
     * <p>
     * EX接続の確認を行う。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    private void checkEXTdsEnrollVerify(PaymentRequest paymentRequest) throws PaymentException {

        // 認証バイパス機能がONの場合、本処理は実行しない
        String authBypassFlg = paymentRequest.getValue(PaymentRequest.Keys.Secret.CREDIT_AUTH_BYPASS);
        if (!PaymentConst.Common.FLG_ON.equals(authBypassFlg)) {
            String ver = getExConVersion();
            if (ver.equals(EX_CON_VER_NON)) {
                // EX接続有無チェック
                throw new PaymentException(PaymentErrorCode.Credit.OL_SPE01001);
            }

            if (ver.equals(EX_CON_VER_1_0) || ver.equals(EX_CON_VER_1_1)) {
                // EX接続1.0、1.1の場合エラー
                throw new PaymentException(PaymentErrorCode.Credit.OL_SPE01004);
            }

            // EX接続バージョン2.0以降
            // お預かり機能有無チェック（※カードIDもしくはカード認証ハッシュが何らか入力されていた場合のみ）
            if ((PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID))
                || PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDGUARA)))
                && !getWebStoreSettingEntity().isKeepCardUseFlg()) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_SPE01003);
            }

            // お預かり機能有で、不要な入力パラメータチェック
            if (getWebStoreSettingEntity().isKeepCardUseFlg()
                && PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID))
                && PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN))) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE01501);
            }

            // 3Dセキュアサービスが利用可能かどうかチェック
            if (!getWebStoreSettingEntity().isWebapiSecureMpiUseFlg()) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_SPE01004);
            }
        }
    }

    /**
     * <p>
     * 受注番号のチェック。
     * </p>
     *
     * @param orderId 受注番号
     * @throws PaymentException 決済サービス例外
     */
    private void hasProhibitedOrderIdPrefix(PaymentRequest paymentRequest) throws PaymentException {

        String orderId = paymentRequest.getValue(PaymentRequest.Keys.Credit.ORDERID);

        if (!PaymentValidators.NOT_EMPTY.validate(orderId)
            || !PaymentValidators.Credit.ORDERID.validate(orderId)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01101);
        }

        // 予約語が使用されている場合
        // 認証バイパス機能がON場合、本処理は実行しない
        String authBypassFlg = paymentRequest.getValue(PaymentRequest.Keys.Secret.CREDIT_AUTH_BYPASS);
        if (!PaymentConst.Common.FLG_ON.equals(authBypassFlg)) {
            if (!validatePrefix(orderId)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE05502);
            }
        }
    }

    /**
     * <p>
     * 取引認証ハッシュ・カード認証ハッシュを行う。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param certificationCode 認証コード
     * @throws PaymentException 決済サービス例外
     */
    private void authTdsEnrollVerify(PaymentRequest paymentRequest,
        CertificationCode certificationCode) throws PaymentException {

        // 認証バイパス機能がONの場合、本処理は実行しない
        String authBypassFlg = paymentRequest.getValue(PaymentRequest.Keys.Secret.CREDIT_AUTH_BYPASS);
        if (!PaymentConst.Common.FLG_ON.equals(authBypassFlg)) {
            // 取引認証ハッシュ バージョン2.0
            if (!certificationCode.checkGuara(paymentRequest.getValue(PaymentRequest.Keys.Credit.ORDERID),
                paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT),
                decryptStoreSafeNull(getWebStoreSettingEntity().getWebapiExConKey()),
                paymentRequest.getValue(PaymentRequest.Keys.Credit.GUARA))) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE00103);
            }

            // カード認証ハッシュ
            if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID))
                && !certificationCode.checkCardGuara(paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID),
                    decryptStoreSafeNull(getWebStoreSettingEntity().getWebapiExConKey()),
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDGUARA))) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE00101);
            }
        }
    }

    /**
     * <p>
     * 取引可能チェック。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    private void isRightDealStateToGo(PaymentRequest paymentRequest) throws PaymentException {

        WebDealDao webDealDao = new WebDealDao(getTenantSession());
        List<WebDealEntity> webDealEntityList =
            webDealDao.findWebDealByOrderId(paymentRequest.getValue(PaymentRequest.Keys.Credit.ORDERID));
        if (webDealEntityList.isEmpty()) {
            // 取得できない場合は、新規
            return;
        }

        webDealEntity = webDealEntityList.get(0);

        if (WebDealStatus.RECEIPT.getUid() != webDealEntity.getWebDealStatusUid()) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE05503);
        }

        // 同一店舗であるかチェック
        long storeUid = getStoreEntity().getStoreUid();
        if (webDealEntity.getStoreEntity().getStoreUid() != storeUid) {
            throw new PaymentException(
                PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_ORDER_NUMBER_OF_DIFFERENT_STORE);
        }
    }

    /**
     * <p>
     * カード情報のチェック。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 決済サービス例外
     */
    private void checkKeepCard(PaymentRequest paymentRequest, PaymentResponse paymentResponse) throws PaymentException {
        String cardId = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID);
        String cardHolderId = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDHOLDERID);

        // お預かりカード使用有無設定
        boolean isKeepCardEnabled = getWebStoreSettingEntity().isKeepCardUseFlg();
        if (isKeepCardEnabled
            && PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID))) {
            // カードID
            if (!PaymentValidators.Credit.CARDID.validate(cardId)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE01001);
            }

            // カードホルダーID
            if (PaymentValidators.NOT_EMPTY.validate(cardHolderId)) {
                if (!PaymentValidators.Credit.CARDHOLDERID.validate(cardHolderId)) {
                    throw new PaymentException(PaymentErrorCode.Credit.OL_CDE01002);
                }
            } else {
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02018);
            }

            // お預かりカード情報の存在チェック
            KeepCardDao keepCardDao = new KeepCardDao(getTenantSession());
            keepCardEntity = keepCardDao.findKeepCardByCardIDOnly(cardId);

            if (keepCardEntity == null) {
                // 入力されたカードIDが存在しない。
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02004);
            }

            if (!keepCardEntity.getKeepCardHolderId().equals(cardHolderId)) {
                // 入力値とシステムに登録されている、カードIDおよびカードホルダーIDがそれぞれ一致しない。
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02017);
            }

            if (keepCardEntity.getCardStatusUid() == CardStatus.REMOVED.getUid()) {
                // 入力されたカードIDが削除されている。
                setKeepCardResponse(keepCardEntity, paymentResponse);
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02006);
            }

            if (keepCardEntity.getCardStatusUid() == CardStatus.TEMP_UNAVAILABLE.getUid()) {
                // 入力されたカードが一時利用不可に設定されている。
                setKeepCardResponse(keepCardEntity, paymentResponse);
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02007);
            }

            pan = decryptPan(keepCardEntity.getCardNoEncryption());
            cardExpiryMonth = StringUtils.defaultString(keepCardEntity.getExpirationDateMonth());
            cardExpiryYear = StringUtils.defaultString(keepCardEntity.getExpirationDateYear());
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_CARDEXPIRY1, cardExpiryMonth);
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_CARDEXPIRY2, cardExpiryYear);
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_CARDID,
                StringUtils.defaultString(keepCardEntity.getCardId()));
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_CARDHOLDERID,
                StringUtils.defaultString(keepCardEntity.getKeepCardHolderId()));
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_MASKEDPAN,
                StringUtils.defaultString(keepCardEntity.getCardNoMask()));
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_CARDSTATUS,
                StringUtils.defaultString(keepCardEntity.getCardStatusUid().toString()));

        } else {
            // カード直接入力
            pan = getEditCardNo();
            cardExpiryMonth = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY1);
            cardExpiryYear = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY2);
        }
    }

    /**
     * <p>
     * 取引情報のロックと状態チェック。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @return エラーコード
     * @throws PaymentException 決済サービス例外
     */
    private void findOrAddDeal(PaymentRequest paymentRequest) throws PaymentException {

        WebDealEntity webDealEntity = findAndLockByOrderId(paymentRequest, true);

        if (webDealEntity == null) {
            // 存在しない場合、リトライ
            webDealEntity = findAndLockByOrderId(paymentRequest, false);
        }

        this.webDealEntity = webDealEntity;
    }

    /**
     * <p>
     * 既存取引の取得。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param retryFlg リトライフラグ true:リトライする
     * @throws PaymentException 決済サービス例外
     */
    private WebDealEntity findAndLockByOrderId(
        PaymentRequest paymentRequest, boolean retryFlg) throws PaymentException {
        try {

            beginTenantTransaction();

            // 非対面取引の取得
            WebDealDao webDealDao = new WebDealDao(getTenantSession());
            List<WebDealEntity> webDealEntityList =
                webDealDao.findWebDealByOrderId(paymentRequest.getValue(PaymentRequest.Keys.Credit.ORDERID));
            WebDealEntity webDealEntity = null;
            // 非対面取引が0件の場合、新規
            if (webDealEntityList.isEmpty()) {
                // 新規取引作成
                webDealEntity = new WebDealEntity();
                Date now = DateUtility.getCurrentDate();
                // 受注番号
                webDealEntity.setOrderNo(
                    DBUtility.getSafeString(
                        paymentRequest.getValue(PaymentRequest.Keys.Credit.ORDERID), PaymentValidators.Credit.ORDERID));
                // 取引金額
                webDealEntity.setDealAmount(0);
                // 分割回数
                webDealEntity.setInstallmentCount(0);
                // 操作可能フラグ
                webDealEntity.setOperationPossibleFlg(true);
                // ロックフラグ
                webDealEntity.setLockFlg(true);
                // エラー回数
                webDealEntity.setErrorCount(0);
                // 結果種別
                webDealEntity.setResultType(true);
                // 受付日
                webDealEntity.setReceiptDate(now);
                // インキューフラグ
                webDealEntity.setInQueueFlg(false);
                // 非対面取引結果状態
                webDealEntity.setWebDealResultStatusUid(WebDealResultStatus.OPERATING.getUid());
                // 取引種別
                webDealEntity.setDealTypeUid(DealType.RECEIPT.getUid());
                // 非対面取引状態
                webDealEntity.setWebDealStatusUid(WebDealStatus.RECEIPT.getUid());
                // 端末UID
                webDealEntity.setTerminalEntity(getTerminalEntity());
                // カード状態
                webDealEntity.setCardStatusUid(CardStatus.AVAILABLE.getUid());
                // 取引操作種別
                webDealEntity.setDealOperationTypeUid(DealOperationType.TDS_ENROLL_VERIFY.getUid());
                // 決済手段
                webDealEntity.setPaymentWayUid(PaymentWay.CREDIT.getUid());
                // 店舗UID
                webDealEntity.setStoreEntity(getStoreEntity());
                // 決済種別
                webDealEntity.setPaymentTypeUid(PaymentType.CREDIT.getUid());
                // 操作種別
                webDealEntity.setOperateTypeUid(OperateType.CREDIT_WEB_3D_SECURE_REGISTER_CONFIRM_RECEIPT.getUid());
                // 提携カードUID
                webDealEntity.setAffiliatedCardEntity(getAffiliatedCardEntity());
                // 支払区分
                webDealEntity.setCreditPaymentTypeUid(CreditPaymentType.LUMP.getUid());
                webDealEntity.setRegisteredDate(now);
                webDealEntity.setRegisterUserEntity(getClientCompanyUser());
                webDealEntity.setModifiedDate(now);
                webDealEntity.setModifyUserEntity(getClientCompanyUser());

                try {
                    webDealDao.insert(webDealEntity);
                } catch (ConstraintViolationException ce) {
                    if (PaymentConst.Common.ERR_CD_DUPLICATE_KEY_VALUE.equals(ce.getSQLState())) {
                        // 一意制約エラーの場合、リトライ
                        if (retryFlg) {
                            return null;
                        } else {
                            throw ce;
                        }
                    } else {
                        throw ce;
                    }
                }
            } else {
                webDealEntity = webDealEntityList.get(0);
                webDealEntity = webDealDao.getAndLock(WebDealEntity.class, webDealEntity.getWebDealUid());

                if (webDealEntity.isLockFlg()) {
                    // 処理中の場合
                    commitTenantTransaction();
                    throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01003);
                }

                if (WebDealStatus.RECEIPT.getUid() != webDealEntity.getWebDealStatusUid()) {
                    throw new PaymentException(PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_WEB_DEAL_STATUS_ERROR);
                }

                Date now = DateUtility.getCurrentDate();
                // 処理中に更新
                webDealEntity.setLockFlg(true);
                webDealEntity.setOperateTypeUid(OperateType.CREDIT_WEB_3D_SECURE_REGISTER_CONFIRM.getUid());
                webDealEntity.setDealTypeUid(DealType.RECEIPT.getUid());
                webDealEntity.setDealOperationTypeUid(DealOperationType.TDS_ENROLL_VERIFY.getUid());
                webDealEntity.setWebDealResultStatusUid(WebDealResultStatus.OPERATING.getUid());
                webDealEntity.setLastDealModifiedDate(now);
                webDealEntity.setLastModifiedDate(now);
                webDealEntity.setLastResultCd(null);
                webDealEntity.setModifiedDate(now);
                webDealEntity.setModifyUserEntity(getClientCompanyUser());

                webDealDao.update(webDealEntity);
            }
            commitTenantTransaction();
            return webDealEntity;
        } finally {
            rollbackTenantTransaction();
        }
    }

    /**
     * <p>
     * 取引実行。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    private void dealMainTdsEnrollVerify(PaymentRequest paymentRequest) throws PaymentException {

        // 受付処理
        // パラメータの値のチェック
        checkParamAndSetToDealAndHistory(paymentRequest);

        // 3-D登録確認処理
        executeTdSecure(paymentRequest);

    }

    /**<p>MUNの3Dセキュアモジュールを実行する。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    private void executeTdSecure(PaymentRequest paymentRequest) throws PaymentException {

        // 過去有効期限かどうかのチェック
        checkCardExpiry();
        if (!PaymentErrorCode.Credit.OL_SUCCESS.equals(tdsErrorCode)) {
            return;
        }

        // 3-Dセキュア処理（3-D登録確認）を実行する
        String outAuthAvailable = "";
        String outAuthResult = "";
        // MPI入力パラメータの作成
        MpiRequestEnrollVerify mpiRequestEnrollVerify = setApplicationProperty(paymentRequest);
        boolean isError = false;
        try {
            // MPIモジュールの呼び出し
            MpiClient mpiClient = new MpiClient();
            mpiResponseEnrollVerify = mpiClient.tdsEnrollVerify(mpiRequestEnrollVerify);

            // 結果コード
            String result = mpiResponseEnrollVerify.getResult();
            // ECI
            String tdsEci = mpiResponseEnrollVerify.getEci();
            // 登録確認結果
            outAuthAvailable = mpiResponseEnrollVerify.getAuthAvailable();
            // 支払人認証結果（トランザクションステータス区分）
            outAuthResult = mpiResponseEnrollVerify.getAuthResult();

            if (!MpiResponseEnrollVerify.RESULT_SUCCESS.equals(result)) {
                // 異常
                isError = true;
                checkTdsResult(result);
            } else {
                // 正常
                if (MpiResponseEnrollVerify.RESULT_CD_RETURN.equals(mpiResponseEnrollVerify.getResultCd())) {
                    // 電文上ECIおよびエラーコードの設定
                    if (MpiResponseEnrollVerify.AUTH_AVAILABLE_APPLICABLE.equals(outAuthAvailable)
                        && MpiResponseEnrollVerify.AUTH_RESULT_SUCCESS.equals(outAuthResult)
                        && (MpiResponseEnrollVerify.ECI_SUCCESS_05.equals(tdsEci)
                            || MpiResponseEnrollVerify.ECI_SUCCESS_02.equals(tdsEci))) {
                        tdsEciType = MpiResponseEnrollVerify.ECI_TYPE_05;
                    } else if (MpiResponseEnrollVerify.AUTH_AVAILABLE_NON_APPLICABLE.equals(outAuthAvailable)) {
                        tdsEciType = MpiResponseEnrollVerify.ECI_TYPE_06;
                        tdsErrorCode = PaymentErrorCode.Credit.OL_TDS01103;
                        isError = true;
                    } else if (MpiResponseEnrollVerify.AUTH_AVAILABLE_OTHER.equals(outAuthAvailable)) {
                        tdsEciType = MpiResponseEnrollVerify.ECI_TYPE_07;
                        tdsErrorCode = PaymentErrorCode.Credit.OL_TDS01203;
                        isError = true;
                    } else if ("".equals(outAuthAvailable) && "".equals(outAuthResult)
                        && MpiResponseEnrollVerify.ECI_NON.equals(tdsEci)) {
                        tdsEciType = MpiResponseEnrollVerify.ECI_TYPE_07;
                        tdsErrorCode = PaymentErrorCode.Credit.OL_TDS01202;
                        isError = true;
                    } else {
                        tdsEciType = MpiResponseEnrollVerify.ECI_TYPE_07;
                        tdsErrorCode = PaymentErrorCode.Credit.OL_TDS01401;
                        isError = true;
                    }
                }
            }
        } catch (MpiClientTimeoutException e) {
            // 3-Dセキュアモジュールエラー時の処理
            tdsEciType = MpiResponseEnrollVerify.ECI_TYPE_07;
            tdsErrorCode = PaymentErrorCode.Credit.OL_TDS01401;
            isError = true;
        } catch (MpiClientException e) {
            // 3-Dセキュアモジュールエラー時の処理
            tdsEciType = MpiResponseEnrollVerify.ECI_TYPE_07;
            tdsErrorCode = PaymentErrorCode.Credit.OL_TDS01401;
            isError = true;
        } catch (PaymentException e) {
            isError = true;
            throw e;
        } finally {
            if (isError) {
                // 外部サービス通信エラー履歴
//                PaymentLogicCreditCommons.insertServiceCommErrorHis(mpiRequestEnrollVerify,
//                    mpiResponseEnrollVerify, getCommId(), getClientCompanyUser(),
//                    getCommonRequestHistoryEntity(), getTenantSession());
            }
        }
    }

    /**<p>過去有効期限のチェック。</p>
     *
     * @throws PaymentException 決済サービス例外
     */
    private void checkCardExpiry() throws PaymentException {

        int yy = Integer.parseInt(DateUtility.getTodayYY()) + 20;
        // システム年月を1日で取得
        String sysdateStr = DateUtility.getTodayYY() + DateUtility.getTodayMM() + FIRST_DATE;
        // システム年月+20年後を1日で取得
        String sysdate20OverStr = yy + DateUtility.getTodayMM() + FIRST_DATE;
        // 入力年月を1日で取得
        String inputDateStr = cardExpiryYear + cardExpiryMonth + FIRST_DATE;
        // 過去有効期限、未来20年後より新しい年月の場合のチェック
        if (DateUtility.convertYYMMDDToDate(sysdateStr)
            .after(DateUtility.convertYYMMDDToDate(inputDateStr))
            || DateUtility.convertYYMMDDToDate(inputDateStr)
            .after(DateUtility.convertYYMMDDToDate(sysdate20OverStr))) {

            tdsEciType = MpiResponseEnrollVerify.ECI_TYPE_07;
            tdsErrorCode = PaymentErrorCode.Credit.OL_TDS01402;
        }
    }

    /**<p>MPI入力パラメータの作成。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @return MPI入力パラメータ
     */
    private MpiRequestEnrollVerify setApplicationProperty(PaymentRequest paymentRequest) {

        ApplicationProperty appProperty = ApplicationConfig.getApplicationProperty();
        MpiRequestEnrollVerify mpiRequestEnrollVerify = new MpiRequestEnrollVerify();
        // MPI入力パラメータの作成
        mpiRequestEnrollVerify.setRequestKameiId(
            appProperty.getStringValue(ApplicationProperty.CORE_TDS_MUN_IN_REQUEST_KAMEI_ID));
        mpiRequestEnrollVerify.setKameiPsw(appProperty.getStringValue(ApplicationProperty.CORE_TDS_MUN_IN_KAMEI_PSW));
        mpiRequestEnrollVerify.setKameiId(appProperty.getStringValue(ApplicationProperty.CORE_TDS_MUN_IN_KAMEI_ID));
        mpiRequestEnrollVerify.setKameiDatetime(DateUtility.formatDateToYYYYMMDDHHMMSS(new Date()));
        mpiRequestEnrollVerify.setKingaku(paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT));
        mpiRequestEnrollVerify.setCardKaiinNo(pan);
        mpiRequestEnrollVerify.setYukoMmyy(cardExpiryMonth + cardExpiryYear);
        mpiRequestEnrollVerify.setMerchant(getWebStoreSettingEntity().getWebapiAuthMemStoreName());
        mpiRequestEnrollVerify.setHttpAccept(paymentRequest.getValue(PaymentRequest.Keys.Credit.ACCEPT));
        mpiRequestEnrollVerify.setHttpUserAgent(paymentRequest.getValue(PaymentRequest.Keys.Credit.USERAGENT));
        mpiRequestEnrollVerify.setTermUrl(paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMURL));

        return mpiRequestEnrollVerify;
    }

    /**<p>MUNの3Dセキュアモジュールのチェック。</p>
     *
     * @param result 結果コード
     */
    private void checkTdsResult(String result) {

        // 結果コードが正常でない場合のチェック
        tdsErrorCode = ResultConverter.convertResult(result);
        tdsEciType = ResultConverter.convertResultEciType(result);

        // MUN社AMEX、DINERSカード未対応処理。
        // 将来的にMUN社でAMEXとDINERSの両方に対応した場合のみ削除可能。片方のみ対応した場合は削除不能。
        int cardlength = pan.length();
        // AMEX(15文字)、DINERS(14文字)かチェック
        if (cardlength == 14 || cardlength == 15) {
            // カード発行会社が3Dセキュアサービス未参加に更新
            tdsErrorCode = PaymentErrorCode.Credit.OL_TDS01102;
            tdsEciType = MpiResponseEnrollVerify.ECI_TYPE_06;
        }
    }

    /**<p>決済共通リクエストのチェック。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    private void checkParamAndSetToDealAndHistory(PaymentRequest paymentRequest) throws PaymentException {

        recvCoCd = paymentRequest.getValue(PaymentRequest.Keys.Credit.RECVCOCODE);

        // 3DSecure パラメータ
        // 3Dセキュア与信実行閾値(必須)
        if (!PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.AUTHEXE))
            || !PaymentValidators.Credit.AUTHEXE.validate(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.AUTHEXE))) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01122);
        }

        // HttpAccept(必須)
        if (!PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.ACCEPT))
            || !PaymentValidators.Credit.ACCEPT.validate(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.ACCEPT))) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01123);
        }

        // HttpUserAgent(必須)
        if (!PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.USERAGENT))
            || !PaymentValidators.Credit.USERAGENT.validate(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.USERAGENT))) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01124);
        }

        // 本人認証結果戻りURL(必須)
        if (!PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMURL))
            || !PaymentValidators.Credit.TERMURL.validate(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMURL))) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01125);
        }

        // 商品コード(任意)
        String goods = paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS);
        if (PaymentValidators.NOT_EMPTY.validate(goods)) {
            if (!PaymentValidators.Credit.GOODS.validate(goods)
                || !PaymentValidators.Credit.GOODS.validateLength(goods)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01112);
            }
        }

        // オプション1～3 (任意)
        String option1 = paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION1);
        if (PaymentValidators.NOT_EMPTY.validate(option1)
            && !PaymentValidators.Credit.OPTION1.validate(option1)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01108);
        }

        String option2 = paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION2);
        if (PaymentValidators.NOT_EMPTY.validate(option2)
            && !PaymentValidators.Credit.OPTION2.validate(option2)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01109);
        }

        String option3 = paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION3);
        if (PaymentValidators.NOT_EMPTY.validate(option3)
            && !PaymentValidators.Credit.OPTION3.validate(option3)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01110);
        }

        // カード番号(必須)
        if (PaymentValidators.NOT_EMPTY.validate(pan)) {
            if (!PaymentValidators.Credit.PAN.validate(pan)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01102);
            }
        } else {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04802);
        }

        // 有効期限[年] (必須)
        if (PaymentValidators.NOT_EMPTY.validate(cardExpiryYear)) {
            if (!PaymentValidators.Credit.CARDEXPIRY2.validate(cardExpiryYear)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01103);
            }
        } else {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04803);
        }

        // 有効期限[月] (必須)
        if (PaymentValidators.NOT_EMPTY.validate(cardExpiryMonth)) {
            if (!PaymentValidators.Credit.CARDEXPIRY1.validate(cardExpiryMonth)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01104);
            }
        } else {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04804);
        }

        // 支払区分(必須)
        int payMode = 0;
        if (!PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE))) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04805);
        } else {
            if (!PaymentValidators.Credit.PAYMODE.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE))
                || !PaymentValidators.Credit.PAYMODE.validateLength(
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE))) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE00801);
            } else {
                payMode = Integer.parseInt(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE));
            }
        }

        // 支払区分がボーナス併用(31)または分割(61)の場合にチェック実施
        if (CreditPaymentType.BONUS_COMB.getUid() == payMode
            || CreditPaymentType.INSTALLMENT.getUid() == payMode) {
            // 分割回数
            String installCount = paymentRequest.getValue(PaymentRequest.Keys.Credit.INSTALLCOUNT);
            // 必須チェック
            if (!PaymentValidators.NOT_EMPTY.validate(installCount)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01107);
            }
            if (!PaymentValidators.Credit.INSTALLCOUNT.validate(installCount)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01107);
            }
            // 分割回数に0回及び1回を指定が指定された場合、エラー
            if ("0".equals(installCount) || LUMP_INSTALL_COUNT.equals(installCount)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01107);
            }
        }

        // 加盟店契約会社コードのチェック
        checkCreditCardCompany(paymentRequest);
        if (!PaymentValidators.NOT_EMPTY.validate(recvCoCd)) {
            creditCoEntity =
                PaymentLogicCreditCommons.dispachCardCompany(pan,
                    getCreditTerminalEntity().getTerminalEntity().getTerminalId(), false, false, getCommonSession());
            recvCoCd = creditCoEntity.getMemberStoreCoCd();
        } else {
            // 「カード会社情報の問合せ」で取得したカード会社
            creditCoEntity = getCreditCardCoEntity();
        }
        // 提携先判定
        Map<String, Object> allianceMap = PaymentLogicCreditCommons.allianceDecision(
            recvCoCd, this.pan, paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE),
            getCreditTerminalEntity().getTerminalEntity().getTerminalId(), false, getCommonSession());
        membStoreNo = (String) allianceMap.get(PaymentLogicCreditCommons.MEMBER_STORE_CARD_KEY);

        // 取引金額(必須)
        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT))) {
            if (!PaymentValidators.Credit.AMOUNT.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT))
                || !PaymentValidators.Credit.AMOUNT.validateLength(
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT))) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01111);
            }
        } else {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04806);
        }

        // 内部処理用分割回数取得
        tdsInstallCount = getInstallCountInfo(paymentRequest, Integer.toString(payMode));

        // カード情報の入力チェックまで完了した段階で保持カード登録対象とする
        addCardFlg = true;
    }

    /**<p>取引結果の記録。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    private void setSuccessDealResult(PaymentRequest paymentRequest) throws PaymentException {

        try {
            beginTenantTransaction();

            WebDealDao webDealDao = new WebDealDao(getTenantSession());
            WebDealHistoryDao webDealHistoryDao = new WebDealHistoryDao(getTenantSession());
            CenterDealDao centerDealDao = new CenterDealDao(getTenantSession());
            CenterDealHistoryDao centerDealHistoryDao = new CenterDealHistoryDao(getTenantSession());

            WebDealEntity webDealEntityLock = webDealDao.getAndLock(WebDealEntity.class, webDealEntity.getWebDealUid());

            Date now = DateUtility.getCurrentDate();
            // 非対面取引
            if (tdsErrorCode.equals(PaymentErrorCode.Credit.OL_SUCCESS)) {
                // 最終結果コード
                webDealEntityLock.setLastResultCd(PaymentErrorCode.Credit.OL_SUCCESS);
                // 結果種別
                webDealEntityLock.setResultType(true);
                // 非対面取引結果状態
                webDealEntityLock.setWebDealResultStatusUid(DealResultStatus.SUCCESS.getUid());
            } else {
                // エラー回数
                webDealEntityLock.setErrorCount(webDealEntity.getErrorCount() + 1);
                ApplicationProperty appProperty = ApplicationConfig.getApplicationProperty();
                if (appProperty.getIntValue(
                    ApplicationProperty.PSSGW_CORE_CREDIT_DEAL_AUTH_UNAVAILABLECOUNT)
                        <= webDealEntity.getErrorCount()) {
                    // 操作可能フラグ
                    webDealEntityLock.setOperationPossibleFlg(false);
                }
                // 最終結果コード
                webDealEntityLock.setLastResultCd(tdsErrorCode);
                // 結果種別
                webDealEntityLock.setResultType(false);
                // 非対面取引結果状態
                webDealEntityLock.setWebDealResultStatusUid(DealResultStatus.ERROR.getUid());
            }
            // 取引金額
            webDealEntityLock.setDealAmount(DBUtility.getSafeInteger(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.AMOUNT), PaymentValidators.Credit.AMOUNT));
            // 分割回数
            webDealEntityLock.setInstallmentCount(Integer.parseInt(tdsInstallCount));

            // オプション１
            webDealEntityLock.setOption1(
                DBUtility.getSafeStringOfNull(
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION1), PaymentValidators.Credit.OPTION1));
            // オプション２
            webDealEntityLock.setOption2(
                DBUtility.getSafeStringOfNull(
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION2), PaymentValidators.Credit.OPTION2));
            // オプション３
            webDealEntityLock.setOption3(
                DBUtility.getSafeStringOfNull(
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION3), PaymentValidators.Credit.OPTION3));
            // POSレシート番号
            // webDealEntityLock.setPosReceiptNo(paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO));
            // 20160609 NT
            webDealEntityLock.setPosReceiptNo(
                DBUtility.getSafeStringOfNull(
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO),
                    PaymentValidators.Credit.POSRECEIPTNO));
            // 決済連動用ユニーク番号
            if (getClientCompanyEntity().isPaymentLinkUseFlg()) {
                webDealEntityLock.setPayLinkUniqueNo(
                    DBUtility.getSafeStringOfNull(
                        paymentRequest.getValue(
                            PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                            PaymentValidators.Credit.SETTLEMENTINTERLOCKINGUNIQUENO));
            }
            // 加盟店契約会社コード
            webDealEntityLock.setMemberStoreCoCd(DBUtility.getSafeStringOfNull(recvCoCd,
                PaymentValidators.Credit.RECVCOCODE));
            String itemCd = paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS);
            if (StringUtils.isNotEmpty(itemCd)) {
                webDealEntityLock.setItemCd(DBUtility.getSafeStringOfNull(itemCd, PaymentValidators.Credit.GOODS));
            } else {
                webDealEntityLock.setItemCd(getCreditTerminalEntity().getDefaultItemCd());
            }
            // POSデータコード
            webDealEntityLock.setPosDataCd(CapsRequestAuthory.POSDATACODE_CREDIT_TDS_ENROLLVERIFY_ECI);
            if (mpiResponseEnrollVerify != null) {
                if (MpiResponseEnrollVerify.ECI_NON.equals(mpiResponseEnrollVerify.getEci())) {
                    webDealEntityLock.setPosDataCd(CapsRequestAuthory.POSDATACODE_CREDIT_TDS_ENROLLVERIFY_ECI07);
                }
            }
            // 加盟店業種コード
            webDealEntityLock.setMemberStoreCategoryCd(getStoreEntity().getMemberStoreCategoryCd());
            // 加盟店会社コード
            webDealEntityLock.setMemberStoreCompanyCd(getStoreEntity().getMemberStoreCompanyCd());
            // 加盟店端末番号
            webDealEntityLock.setMemberStoreTerminalNo(getCreditTerminalEntity().getCompanyTerminalId());
            // 加盟店番号
            // 提携先判定
            webDealEntityLock.setMemberStoreNo(membStoreNo);
            // 最終取引更新日時
            webDealEntityLock.setLastDealModifiedDate(now);
            // ロックフラグ
            webDealEntityLock.setLockFlg(false);
            // ECI
            webDealEntityLock.setEci(tdsEciType);
            if (mpiResponseEnrollVerify != null) {
                // 3Dセキュア認証結果－VERes
                webDealEntityLock.setVeres(mpiResponseEnrollVerify.getAuthAvailable());
                // 3Dセキュア認証結果－PARes
                webDealEntityLock.setPares(mpiResponseEnrollVerify.getAuthResult());
            }
            // 提携カードフラグ
            if (getAffiliatedCardEntity() != null) {
                webDealEntityLock.setAffiliatedCardFlg(true);
            } else {
                webDealEntityLock.setAffiliatedCardFlg(false);
            }

            // カード会社名称
            webDealEntityLock.setCreditCardCoName(creditCoEntity.getCreditCardCoName());

            // 提携カード名
            if (getAffiliatedCardEntity() != null) {
                webDealEntityLock.setAffiliatedCardName(getAffiliatedCardEntity().getAffiliatedCardName());
            }
            // カード会社UID
            webDealEntityLock.setCreditCardCoEntity(creditCoEntity);
            // 店舗ID
            webDealEntityLock.setStoreId(getStoreEntity().getStoreId());
            // 最終更新日時
            webDealEntityLock.setLastModifiedDate(now);
            // カード番号（マスク）
            webDealEntityLock.setCardNoMask(CardNoUtility.maskWithoutFirst6Last4(getSafePan(pan)));
            // カード番号（下4桁）
            webDealEntityLock.setCardNoLast4digits(CardNoUtility.getLast4digits(getSafePan(pan)));
            // 有効期限（月）
            webDealEntityLock.setExpirationDateMonth(cardExpiryMonth);
            // 有効期限（年）
            webDealEntityLock.setExpirationDateYear(cardExpiryYear);
            // 支払区分
            webDealEntityLock.setCreditPaymentTypeUid(getSafePaymode(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.PAYMODE)));
            webDealEntityLock.setModifiedDate(now);
            webDealEntityLock.setModifyUserEntity(getClientCompanyUser());

            // 非対面取引履歴
            now = DateUtility.getCurrentDate();
            webDealHistoryEntity = new WebDealHistoryEntity();
            if (tdsErrorCode.equals(PaymentErrorCode.Credit.OL_SUCCESS)) {
                // 結果コード
                webDealHistoryEntity.setResultCd(PaymentErrorCode.Credit.OL_SUCCESS);
                // 結果種別
                webDealHistoryEntity.setResultType(true);
                // 非対面取引結果状態
                webDealHistoryEntity.setWebDealResultStatusUid(WebDealResultStatus.SUCCESS.getUid());
                // 変更後取引金額
                webDealHistoryEntity.setModifiedDealAmount(webDealEntityLock.getDealAmount());
                // 非対面取引状態
                webDealHistoryEntity.setWebDealStatusUid(WebDealStatus.RECEIPT.getUid());
            } else {
                webDealHistoryEntity.setResultCd(tdsErrorCode);
                webDealHistoryEntity.setResultType(false);
                webDealHistoryEntity.setWebDealResultStatusUid(WebDealResultStatus.ERROR.getUid());
            }
            // 取引金額
            webDealHistoryEntity.setDealAmount(webDealEntityLock.getDealAmount());
            // カード番号（マスク）
            webDealHistoryEntity.setCardNoMask(webDealEntityLock.getCardNoMask());
            // カード番号（下4桁）
            webDealHistoryEntity.setCardNoLast4digits(webDealEntityLock.getCardNoLast4digits());
            // 有効期限（月）
            webDealHistoryEntity.setExpirationDateMonth(webDealEntityLock.getExpirationDateMonth());
            // 有効期限（年）
            webDealHistoryEntity.setExpirationDateYear(webDealEntityLock.getExpirationDateYear());
            // 取引更新日時
            webDealHistoryEntity.setDealModifiedDate(now);
            // 処理時間(msec)
            webDealHistoryEntity.setProcessTime(getProcessTime());
            // ECI
            webDealHistoryEntity.setEci(tdsEciType);
            if (mpiResponseEnrollVerify != null) {
                // 3Dセキュア認証結果－VERes
                webDealHistoryEntity.setVeres(mpiResponseEnrollVerify.getAuthAvailable());
                // 3Dセキュア認証結果－PARes
                webDealHistoryEntity.setPares(mpiResponseEnrollVerify.getAuthResult());
            }
            // 非対面取引UID
            webDealHistoryEntity.setWebDealEntity(webDealEntityLock);
            // 取引種別
            webDealHistoryEntity.setDealTypeUid(DealType.RECEIPT.getUid());
            // 取引操作種別
            webDealHistoryEntity.setDealOperationTypeUid(DealOperationType.TDS_ENROLL_VERIFY.getUid());
            // 操作種別
            webDealHistoryEntity.setOperateTypeUid(OperateType.CREDIT_WEB_3D_SECURE_REGISTER_CONFIRM_RECEIPT.getUid());
            webDealHistoryEntity.setRegisteredDate(now);
            webDealHistoryEntity.setRegisterUserEntity(getClientCompanyUser());

            // センター取引
            now = DateUtility.getCurrentDate();
            CenterDealEntity centerDealEntity = new CenterDealEntity();
            if (tdsErrorCode.equals(PaymentErrorCode.Credit.OL_SUCCESS)) {
                // 非対面取引結果状態
                centerDealEntity.setWebDealResultStatusUid(WebDealResultStatus.SUCCESS.getUid());
            } else {
                // 非対面取引結果状態
                centerDealEntity.setWebDealResultStatusUid(WebDealResultStatus.ERROR.getUid());
            }
            // 加盟店契約会社コード
            centerDealEntity.setMemberStoreCoCd(webDealEntityLock.getMemberStoreCoCd());
            // 加盟店名称
            centerDealEntity.setMemberStoreName(getStoreEntity().getMemberStoreName());
            // 加盟店名称（カナ）
            centerDealEntity.setMemberStoreNameKana(getStoreEntity().getMemberStoreNameKana());
            // 商品コード
            centerDealEntity.setItemCd(webDealEntityLock.getItemCd());
            // 分割回数
            centerDealEntity.setInstallmentCount(webDealEntityLock.getInstallmentCount());
            // 非対面取引UID
            centerDealEntity.setWebDealEntity(webDealEntityLock);
            // センター取引種別
            centerDealEntity.setCenterDealTypeUid(CenterDealType.RECEIPT.getUid());
            // センター取引状態
            centerDealEntity.setCenterDealStatusUid(CenterDealStatus.RECEIPT.getUid());
            // 支払区分
            centerDealEntity.setCreditPaymentTypeUid(webDealEntityLock.getCreditPaymentTypeUid());
            // カード会社UID
            centerDealEntity.setCreditCardCoEntity(webDealEntityLock.getCreditCardCoEntity());
            centerDealEntity.setRegisteredDate(now);
            centerDealEntity.setRegisterUserEntity(getClientCompanyUser());
            centerDealEntity.setModifiedDate(now);
            centerDealEntity.setModifyUserEntity(getClientCompanyUser());

            // センター取引履歴
            CenterDealHistoryEntity centerDealHistoryEntity = new CenterDealHistoryEntity();
            if (tdsErrorCode.equals(PaymentErrorCode.Credit.OL_SUCCESS)) {
                // 取引結果種別
                centerDealHistoryEntity.setDealResultType(true);
                // 非対面取引結果状態
                centerDealHistoryEntity.setWebDealResultStatusUid(WebDealResultStatus.SUCCESS.getUid());
            } else {
                // 取引結果種別
                centerDealHistoryEntity.setDealResultType(false);
                // 非対面取引結果状態
                centerDealHistoryEntity.setWebDealResultStatusUid(WebDealResultStatus.ERROR.getUid());
            }
            // 加盟店契約会社コード
            centerDealHistoryEntity.setMemberStoreCoCd(webDealEntityLock.getMemberStoreCoCd());
            // 取引金額（要求）
            centerDealHistoryEntity.setDealAmountRequest(webDealEntityLock.getDealAmount());
            // 商品コード
            centerDealHistoryEntity.setItemCd(webDealEntityLock.getItemCd());
            // 加盟店業種コード
            centerDealHistoryEntity.setMemberStoreCategoryCd(getStoreEntity().getMemberStoreCategoryCd());
            // 加盟店会社コード
            centerDealHistoryEntity.setMemberStoreCompanyCd(getStoreEntity().getMemberStoreCompanyCd());
            // 加盟店端末番号
            centerDealHistoryEntity.setMemberStoreTerminalNo(webDealEntityLock.getMemberStoreTerminalNo());
            // 加盟店番号
            centerDealHistoryEntity.setMemberStoreNo(webDealEntityLock.getMemberStoreNo());
            // 処理時間(msec)
            centerDealHistoryEntity.setProcessTime(0L);
            // 非対面取引履歴UID
            centerDealHistoryEntity.setWebDealHistoryEntity(webDealHistoryEntity);
            // センター取引UID
            centerDealHistoryEntity.setCenterDealEntity(centerDealEntity);
            // センター取引種別
            centerDealHistoryEntity.setCenterDealTypeUid(CenterDealType.RECEIPT.getUid());
            // センター取引状態
            centerDealHistoryEntity.setCenterDealStatusUid(CenterDealStatus.RECEIPT.getUid());
            // 売上ファイル状態
            centerDealHistoryEntity.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
            // 売上ファイル送信状態
            centerDealHistoryEntity.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
            // 支払区分
            centerDealHistoryEntity.setCreditPaymentTypeUid(webDealEntityLock.getCreditPaymentTypeUid());
            centerDealHistoryEntity.setRegisteredDate(now);
            centerDealHistoryEntity.setRegisterUserEntity(getClientCompanyUser());
            centerDealHistoryEntity.setModifiedDate(now);
            centerDealHistoryEntity.setModifyUserEntity(getClientCompanyUser());

            webDealDao.update(webDealEntityLock);
            webDealHistoryDao.insert(webDealHistoryEntity);
            centerDealDao.insert(centerDealEntity);
            centerDealHistoryDao.insert(centerDealHistoryEntity);
            // 保持カード
            insertOrUpdateHoldingCard();

            webDealEntity = webDealEntityLock;

            commitTenantTransaction();
        } finally {
            rollbackTenantTransaction();
        }
    }

    /**<p>取引結果の記録（エラー）。</p>
    *
    * @param paymentRequest 決済共通リクエスト
    * @param checkOperationPossible 次操作実行可能チェックフラグ
    * @param errorCode エラーコード
    * @throws PaymentException 決済サービス例外
    */
    private void setFailDealResult(PaymentRequest paymentRequest,
        boolean checkOperationPossible,
        String errorCode) throws PaymentException {

        try {
            beginTenantTransaction();

            WebDealDao webDealDao = new WebDealDao(getTenantSession());
            WebDealHistoryDao webDealHistoryDao = new WebDealHistoryDao(getTenantSession());

            WebDealEntity webDealEntityLock = webDealDao.getAndLock(WebDealEntity.class, webDealEntity.getWebDealUid());

            Date now = DateUtility.getCurrentDate();
            if (checkOperationPossible) {
                // 支払区分の取得
                Integer payMode = getSafePaymode(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE));
                String installmentCount = getInstallCountInfo(paymentRequest, Integer.toString(payMode));

                // 分割回数
                webDealEntityLock.setInstallmentCount(DBUtility.getSafeInteger(installmentCount,
                    PaymentValidators.Credit.INSTALLCOUNT));
                // オプション１
                webDealEntityLock.setOption1(DBUtility.getSafeStringOfNull(
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION1), PaymentValidators.Credit.OPTION1));
                // オプション２
                webDealEntityLock.setOption2(DBUtility.getSafeStringOfNull(
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION2), PaymentValidators.Credit.OPTION2));
                // オプション３
                webDealEntityLock.setOption3(DBUtility.getSafeStringOfNull(
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION3), PaymentValidators.Credit.OPTION3));
                // POSレシート番号
                webDealEntityLock.setPosReceiptNo(
                    DBUtility.getSafeStringOfNull(
                        paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO),
                        PaymentValidators.Credit.POSRECEIPTNO));
                // 取引金額
                webDealEntityLock.setDealAmount(DBUtility.getSafeInteger(paymentRequest.getValue(
                    PaymentRequest.Keys.Credit.AMOUNT), PaymentValidators.Credit.AMOUNT));
                // 決済連動用ユニーク番号
                if (getClientCompanyEntity().isPaymentLinkUseFlg()) {
                    webDealEntityLock.setPayLinkUniqueNo(
                        DBUtility.getSafeStringOfNull(
                            paymentRequest.getValue(PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                            PaymentValidators.Credit.SETTLEMENTINTERLOCKINGUNIQUENO));
                }
                // 加盟店契約会社コード
                webDealEntityLock.setMemberStoreCoCd(DBUtility.getSafeStringOfNull(recvCoCd,
                    PaymentValidators.Credit.RECVCOCODE));

                // 商品コード
                String itemCd = paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS);
                if (StringUtils.isNotEmpty(itemCd)) {
                    webDealEntityLock.setItemCd(DBUtility.getSafeStringOfNull(itemCd, PaymentValidators.Credit.GOODS));
                } else {
                    webDealEntityLock.setItemCd(getCreditTerminalEntity().getDefaultItemCd());
                }

                // エラー回数
                webDealEntityLock.setErrorCount(webDealEntity.getErrorCount() + 1);
                ApplicationProperty appProperty = ApplicationConfig.getApplicationProperty();
                if (appProperty.getIntValue(
                    ApplicationProperty.PSSGW_CORE_CREDIT_DEAL_AUTH_UNAVAILABLECOUNT)
                    < webDealEntityLock.getErrorCount()) {
                    // 操作可能フラグ
                    webDealEntityLock.setOperationPossibleFlg(false);
                }
                // 店舗ID
                webDealEntityLock.setStoreId(getStoreEntity().getStoreId());
                // カード番号（マスク）
                webDealEntityLock.setCardNoMask(CardNoUtility.maskWithoutFirst6Last4(getSafePan(pan)));
                // カード番号（下4桁）
                webDealEntityLock.setCardNoLast4digits(CardNoUtility.getLast4digits(getSafePan(pan)));
                // 有効期限（月）
                webDealEntityLock.setExpirationDateMonth(
                    DBUtility.getSafeStringOfNull(cardExpiryMonth, PaymentValidators.Credit.CARDEXPIRY1));
                // 有効期限（年）
                webDealEntityLock.setExpirationDateYear(
                    DBUtility.getSafeStringOfNull(cardExpiryYear, PaymentValidators.Credit.CARDEXPIRY2));
                // 支払区分
                webDealEntityLock.setCreditPaymentTypeUid(payMode);
                // 提携カードフラグ
                if (getAffiliatedCardEntity() != null) {
                    webDealEntityLock.setAffiliatedCardFlg(true);
                } else {
                    webDealEntityLock.setAffiliatedCardFlg(false);
                }
                // カード会社名称
                if (creditCoEntity != null) {
                    webDealEntityLock.setCreditCardCoName(creditCoEntity.getCreditCardCoName());
                }

                // 提携カード名
                if (getAffiliatedCardEntity() != null) {
                    webDealEntityLock.setAffiliatedCardName(getAffiliatedCardEntity().getAffiliatedCardName());
                }
                // カード会社UID
                webDealEntityLock.setCreditCardCoEntity(getCreditCardCoEntity());
            }
            // 加盟店端末番号
            webDealEntityLock.setMemberStoreTerminalNo(getCreditTerminalEntity().getCompanyTerminalId());
            // 最終結果コード
            webDealEntityLock.setLastResultCd(errorCode);
            // 最終取引更新日時
            webDealEntityLock.setLastDealModifiedDate(now);
            // ロックフラグ
            webDealEntityLock.setLockFlg(false);
            // 結果種別
            webDealEntityLock.setResultType(false);
            // 最終更新日時
            webDealEntityLock.setLastModifiedDate(now);
            // 非対面取引結果状態
            webDealEntityLock.setWebDealResultStatusUid(DealResultStatus.ERROR.getUid());
            webDealEntityLock.setModifiedDate(now);
            webDealEntityLock.setModifyUserEntity(getClientCompanyUser());

            // 非対面取引履歴
            now = DateUtility.getCurrentDate();
            webDealHistoryEntity = new WebDealHistoryEntity();
            // 取引金額
            webDealHistoryEntity.setDealAmount(DBUtility.getSafeInteger(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.AMOUNT), PaymentValidators.Credit.AMOUNT));
            // カード番号（マスク）
            webDealHistoryEntity.setCardNoMask(webDealEntityLock.getCardNoMask());
            // カード番号（下4桁）
            webDealHistoryEntity.setCardNoLast4digits(webDealEntityLock.getCardNoLast4digits());
            // 有効期限（月）
            webDealHistoryEntity.setExpirationDateMonth(webDealEntityLock.getExpirationDateMonth());
            // 有効期限（年）
            webDealHistoryEntity.setExpirationDateYear(webDealEntityLock.getExpirationDateYear());
            // 結果コード
            webDealHistoryEntity.setResultCd(errorCode);
            // 取引更新日時
            webDealHistoryEntity.setDealModifiedDate(now);
            // 処理時間(msec)
            webDealHistoryEntity.setProcessTime(getProcessTime());
            // 結果種別
            webDealHistoryEntity.setResultType(false);
            // 非対面取引UID
            webDealHistoryEntity.setWebDealEntity(webDealEntityLock);
            // 取引種別
            webDealHistoryEntity.setDealTypeUid(DealType.RECEIPT.getUid());
            // 非対面取引結果状態
            webDealHistoryEntity.setWebDealResultStatusUid(WebDealResultStatus.ERROR.getUid());
            // 取引操作種別
            webDealHistoryEntity.setDealOperationTypeUid(DealOperationType.TDS_ENROLL_VERIFY.getUid());
            // 操作種別
            webDealHistoryEntity.setOperateTypeUid(OperateType.CREDIT_WEB_3D_SECURE_REGISTER_CONFIRM_RECEIPT.getUid());
            webDealHistoryEntity.setRegisteredDate(now);
            webDealHistoryEntity.setRegisterUserEntity(getClientCompanyUser());

            webDealDao.update(webDealEntityLock);
            webDealHistoryDao.insert(webDealHistoryEntity);
            // 保持カード
            if (addCardFlg) {
                insertOrUpdateHoldingCard();
            }

            if (checkOperationPossible) {
                CenterDealDao centerDealDao = new CenterDealDao(getTenantSession());
                CenterDealHistoryDao centerDealHistoryDao = new CenterDealHistoryDao(getTenantSession());

                // センター取引
                now = DateUtility.getCurrentDate();
                CenterDealEntity centerDealEntity = new CenterDealEntity();
                // 加盟店契約会社コード
                centerDealEntity.setMemberStoreCoCd(webDealEntityLock.getMemberStoreCoCd());
                // 加盟店名称
                centerDealEntity.setMemberStoreName(getStoreEntity().getMemberStoreName());
                // 加盟店名称（カナ）
                centerDealEntity.setMemberStoreNameKana(getStoreEntity().getMemberStoreNameKana());
                // 商品コード
                centerDealEntity.setItemCd(webDealEntityLock.getItemCd());
                // 分割回数
                centerDealEntity.setInstallmentCount(webDealEntityLock.getInstallmentCount());
                // 非対面取引UID
                centerDealEntity.setWebDealEntity(webDealEntityLock);
                // センター取引種別
                centerDealEntity.setCenterDealTypeUid(CenterDealType.RECEIPT.getUid());
                // センター取引状態
                centerDealEntity.setCenterDealStatusUid(CenterDealStatus.RECEIPT.getUid());
                // 非対面取引結果状態
                centerDealEntity.setWebDealResultStatusUid(WebDealResultStatus.ERROR.getUid());
                // 支払区分
                centerDealEntity.setCreditPaymentTypeUid(webDealEntityLock.getCreditPaymentTypeUid());
                // カード会社UID
                centerDealEntity.setCreditCardCoEntity(webDealEntityLock.getCreditCardCoEntity());
                centerDealEntity.setRegisteredDate(now);
                centerDealEntity.setRegisterUserEntity(getClientCompanyUser());
                centerDealEntity.setModifiedDate(now);
                centerDealEntity.setModifyUserEntity(getClientCompanyUser());

                // センター取引履歴
                CenterDealHistoryEntity centerDealHistoryEntity = new CenterDealHistoryEntity();
                // 加盟店契約会社コード
                centerDealHistoryEntity.setMemberStoreCoCd(webDealEntityLock.getMemberStoreCoCd());
                // 取引金額（要求）
                centerDealHistoryEntity.setDealAmountRequest(webDealEntityLock.getDealAmount());
                // 商品コード
                centerDealHistoryEntity.setItemCd(webDealEntityLock.getItemCd());
                // 加盟店業種コード
                centerDealHistoryEntity.setMemberStoreCategoryCd(getStoreEntity().getMemberStoreCategoryCd());
                // 加盟店会社コード
                centerDealHistoryEntity.setMemberStoreCompanyCd(getStoreEntity().getMemberStoreCompanyCd());
                // 加盟店端末番号
                centerDealHistoryEntity.setMemberStoreTerminalNo(webDealEntityLock.getMemberStoreTerminalNo());
                // 加盟店番号
                centerDealHistoryEntity.setMemberStoreNo(webDealEntityLock.getMemberStoreNo());
                // 取引結果種別
                centerDealHistoryEntity.setDealResultType(false);
                // 処理時間(msec)
                centerDealHistoryEntity.setProcessTime(0L);
                // 非対面取引履歴UID
                centerDealHistoryEntity.setWebDealHistoryEntity(webDealHistoryEntity);
                // センター取引UID
                centerDealHistoryEntity.setCenterDealEntity(centerDealEntity);
                // センター取引種別
                centerDealHistoryEntity.setCenterDealTypeUid(CenterDealType.RECEIPT.getUid());
                // 非対面取引結果状態
                centerDealHistoryEntity.setWebDealResultStatusUid(WebDealResultStatus.ERROR.getUid());
                // センター取引状態
                centerDealHistoryEntity.setCenterDealStatusUid(CenterDealStatus.RECEIPT.getUid());
                // 売上ファイル状態
                centerDealHistoryEntity.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
                // 売上ファイル送信状態
                centerDealHistoryEntity.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
                // 支払区分
                centerDealHistoryEntity.setCreditPaymentTypeUid(webDealEntityLock.getCreditPaymentTypeUid());
                centerDealHistoryEntity.setRegisteredDate(now);
                centerDealHistoryEntity.setRegisterUserEntity(getClientCompanyUser());
                centerDealHistoryEntity.setModifiedDate(now);
                centerDealHistoryEntity.setModifyUserEntity(getClientCompanyUser());

                centerDealDao.insert(centerDealEntity);
                centerDealHistoryDao.insert(centerDealHistoryEntity);
            }

            webDealEntity = webDealEntityLock;

            commitTenantTransaction();
        } finally {
            rollbackTenantTransaction();
        }
    }

    /**<p>保持カードを保存する。</p>
     *
     */
    private void insertOrUpdateHoldingCard() {
        // 保持カード
        HoldingCardDao holdingCardDao = new HoldingCardDao(getTenantSession());
        HoldingCardEntity holdingCardEntity = null;
        Date now = DateUtility.getCurrentDate();
        if (webDealEntity.getHoldingCardEntity() != null) {
            holdingCardEntity = holdingCardDao.getAndLock(
                HoldingCardEntity.class, webDealEntity.getHoldingCardEntity().getHoldingCardUid());
            String cardNoEncryption = encryptPan(getSafePan(pan));
            holdingCardEntity.setCardNoEncryption(cardNoEncryption);
            holdingCardEntity.setCardNoMask(CardNoUtility.maskWithoutFirst2Last4(getSafePan(pan)));
            holdingCardEntity.setExpirationDateYear(DBUtility.getSafeStringOfNull(
                cardExpiryYear, PaymentValidators.Credit.CARDEXPIRY2));
            holdingCardEntity.setExpirationDateMonth(DBUtility.getSafeStringOfNull(
                cardExpiryMonth, PaymentValidators.Credit.CARDEXPIRY1));

            if (keepCardEntity != null) {
                // お預かりカードUID
                holdingCardEntity.setKeepCardEntity(keepCardEntity);
            }

            holdingCardDao.update(holdingCardEntity);
        } else {
            holdingCardEntity = new HoldingCardEntity();
            String cardNoEncryption = encryptPan(getSafePan(pan));
            holdingCardEntity.setCardNoEncryption(cardNoEncryption);
            holdingCardEntity.setCardNoMask(CardNoUtility.maskWithoutFirst2Last4(getSafePan(pan)));
            holdingCardEntity.setExpirationDateYear(DBUtility.getSafeStringOfNull(
                cardExpiryYear, PaymentValidators.Credit.CARDEXPIRY2));
            holdingCardEntity.setExpirationDateMonth(DBUtility.getSafeStringOfNull(
                cardExpiryMonth, PaymentValidators.Credit.CARDEXPIRY1));

            if (keepCardEntity != null) {
                // お預かりカードUID
                holdingCardEntity.setKeepCardEntity(keepCardEntity);
            }
            holdingCardEntity.setRegisteredDate(now);
            holdingCardEntity.setWebDealEntity(webDealEntity);
            holdingCardDao.insert(holdingCardEntity);
        }
    }

    /**<p>本人認証画面要求HTMLをエンコードする。</p>
     *
     * @param acsHtml 本人認証画面要求HTML
     * @return 本人認証画面要求HTMLエンコード
     * @throws PaymentException 決済サービス例外
     */
    private String getEncodedAcsHtml(String acsHtml) throws PaymentException {

        String base64URLEncodedStr = null;
        try {
            String base64Str = Base64.encodeBase64String(acsHtml.getBytes("Shift_JIS"));
            base64URLEncodedStr = URLEncoder.encode(base64Str, "EUC-JP");
        } catch (UnsupportedEncodingException e) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_SYZ02901, e);
        }
        return base64URLEncodedStr;
    }

    /**<p>決済共通レスポンス情報（取引結果）の設定。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     * @param capsResponseAuthory CAPSオーソリレスポンス
     * @param authFlag 与信実行フラグ
     * @throws PaymentException 決済サービス例外
     */
    private void setPaymentResponse(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse,
        CapsResponseAuthory capsResponseAuthory,
        boolean authFlag) throws PaymentException {

        String errorCd = PaymentErrorCode.Credit.OL_SUCCESS;
        if (authFlag) {
            // 与信が実行された場合
            if (!capsResponseAuthory.isSuccess()) {
                errorCd = capsResponseAuthory.getResponseCode();
                logger.log(errorCd);
            }
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_PAYMODE, paymentRequest.getValue(
                PaymentRequest.Keys.Credit.PAYMODE));
            // 支払区分がボーナス併用・分割の場合
            int payMode = Integer.parseInt(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE));
            if (payMode == CreditPaymentType.BONUS_COMB.getUid()
                || payMode == CreditPaymentType.INSTALLMENT.getUid()) {
                paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_INSTALLCOUNT,
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.INSTALLCOUNT));
            }
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_SALENUM,
                getSalesSlipNo());
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_LIDM,
                getLidM());
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_CANAPPCOD,
                capsResponseAuthory.getApproveCode());

            // 加盟店契約会社コード
            if (PaymentValidators.NOT_EMPTY.validate(getRecvCoCode())) {
                setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_RECVCOCODE, getRecvCoCode());
            } else {
                paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_RECVCOCODE,
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.RECVCOCODE));
            }

        } else {
            // 与信が実行されていない場合
            if (!PaymentErrorCode.Credit.OL_SUCCESS.equals(tdsErrorCode)) {
                errorCd = tdsErrorCode;
                logger.log(errorCd);
            } else {
                if (mpiResponseEnrollVerify != null) {
                    String acsHtml = mpiResponseEnrollVerify.getAcsHtml();
                    if (PaymentValidators.NOT_EMPTY.validate(acsHtml)) {
                        String html = getEncodedAcsHtml(acsHtml);
                        paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_ACSHTML, html);
                    }
                }
            }
        }

        if (tdsEciType != null) {
            paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_3D_ECI,
                tdsEciType);
        }

        paymentResponse.putValue(PaymentResponse.Keys.Credit.WEB_ERRORID, errorCd);
    }


    @Override
    protected int getDealType(PaymentRequest paymentRequest) {
        return DealType.AUTH.getUid();
    }

    @Override
    protected int getDealOperationType(PaymentRequest paymentRequest) {
        return DealOperationType.RECEIPT_AUTH.getUid();
    }

    @Override
    protected int getOperationType(PaymentRequest paymentRequest) {
        return OperateType.CREDIT_WEB_AUTH.getUid();
    }

    @Override
    protected int getWebDealStatus(PaymentRequest paymentRequest) {
        return WebDealStatus.AUTH.getUid();
    }


    @Override
    protected CommonRequestHistoryEntity
        insertRequestHistoryWebDealCreditAndGetTenantSession(PaymentRequest paymentRequest)
        throws PaymentException {
        // テナントセッションの取得と通信履歴の出力（端末-GW間[要求]）
        return insRequestHisAndGetTenantSession(paymentRequest);
    }

    @Override
    protected void insertResponseHistoryWebDealCredit(
        PaymentRequest paymentRequest,
        PaymentResponse paymentResponse,
        CommonRequestHistoryEntity commonRequestHistoryEntity) {
        // 通信履歴の出力（端末-GW間[応答]）
        Long webDealUid = null;
        Long webDealHistoryUid = null;
        if (webDealEntity != null) {
            webDealUid = webDealEntity.getWebDealUid();
        }
        if (webDealHistoryEntity != null) {
            webDealHistoryUid = webDealHistoryEntity.getWebDealHistoryUid();
        }
        // 与信が実行された場合
        if (getWebDealHistoryEntity() != null) {
            webDealHistoryUid = getWebDealHistoryEntity().getWebDealHistoryUid();
        }
        PaymentLogger logger = PaymentLogger.getLogger(PaymentLogicCreditTdsEnrollVerifyMpiImpl.class);
        logger.info("通信履歴の出力（端末-GW間[応答]）: commId=" + getCommId());
        PaymentLogicCreditCommons.insertResponseHistoryWeb(paymentRequest, paymentResponse,
            getCommId(), webDealUid, webDealHistoryUid,
            null, getClientCompanyUser(), commonRequestHistoryEntity, getTenantSession());
    }

    @Override
    protected String getTimeOutError() {
        return PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_TIME_OUT_ERROR;
    }

    @Override
    protected String getSettingError() {
        return PaymentErrorCode.Credit.ERR_TDS_ENROLL_VERIFY_SETING_ERROR;
    }

    /**
     * <p>CAPSオーソリリクエスト生成。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @return CAPSオーソリリクエスト
     * @throws PaymentException 決済サービス例外
     */
    @Override
    protected CapsRequestAuthory createCapsRequestAuthory(PaymentRequest paymentRequest)
        throws PaymentException {

        // CAPSリクエスト生成（CAPS電文種類によって上に上げるべき）
        CapsRequestAuthory capsRequestAuthory = new CapsRequestAuthory();

        // 宛先センターID
        ApplicationProperty appProperty = ApplicationConfig.getApplicationProperty();
        String centerId = appProperty.getStringValue(ApplicationProperty.PSSGW_CORE_CAPS_PARAM_DEST_CENTER_ID);
        capsRequestAuthory.setCenterCode(centerId);

        // 被仕向会社コード
        capsRequestAuthory.setIndcCompCode(getRecvCoCode());

        // 仕向区分
        capsRequestAuthory.setDestType(CapsRequestAuthory.CENTER_DEAL_DEST_AGENT);

        // 会員番号
        capsRequestAuthory.setCardNo(getPan());

        // プロセシングコード
        capsRequestAuthory.setProcessingCode(CapsRequestAuthory.PROCESSINGCODE_MSCREDIT_AUTHORY);

        // 取引金額
        String amount = paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT);
        capsRequestAuthory.setAmount(amount);

        // システムトレースオーディットナンバ
        // 伝票番号を取得
        long sta = SequenceAccessorUtils.getLongNextSequence(getTenantSession(),
            Sequence.SEQ_STA);
        capsRequestAuthory.setSta(Long.toString(sta));

        // 現地取引日時(GW要求のGW受付日時)
        String localDealDate =
            DateUtility.formatYYMMDDHHMMSS(DateUtility.convertYYYYMMDDHHMMSSToDate(
                paymentRequest.getValue(PaymentRequest.Keys.Secret.RECEPTION_DATE)));
        capsRequestAuthory.setLocalTrdDate(localDealDate);

        // 有効期限
        capsRequestAuthory.setExpirationDate(getCardExpiry2() + getCardExpiry1());

        // 商品コード
        capsRequestAuthory.setCmdtCode(getGoods());

        // POSデータコード
        if (MpiResponseEnrollVerify.ECI_NON.equals(tdsEciType)) {
            capsRequestAuthory.setPosDataCode(CapsRequestAuthory.POSDATACODE_CREDIT_TDS_ENROLLVERIFY_ECI07);
        } else {
            capsRequestAuthory.setPosDataCode(CapsRequestAuthory.POSDATACODE_CREDIT_TDS_ENROLLVERIFY_ECI);
        }

        // ファンクションコード
        capsRequestAuthory.setFunctionCode(CapsRequestAuthory.FUNCTIONCODE_MSCREDIT_AUTHORY);

        // メッセージ理由コード
        capsRequestAuthory.setMsgReasonCode(CapsRequestAuthory.MSG_REASON_CODE_DEFAULT);

        // 加盟店業種コード
        capsRequestAuthory.setMbrStoreTypeCode(getStoreEntity().getMemberStoreCategoryCd());

        // オリジナル金額
        capsRequestAuthory.setOriginalAmount(amount);

        // 加盟店会社コード
        capsRequestAuthory.setMbrStoreCompCode(getStoreEntity().getMemberStoreCompanyCd());

        // 加盟店端末番号
        capsRequestAuthory.setMbrStoreTermNo(getCreditTerminalEntity().getCompanyTerminalId());

        // 加盟店番号
        capsRequestAuthory.setMbrStoreNo(getMemberStoreNo());

        // 取引通貨コード
        capsRequestAuthory.setTrdCurrencyCode(CapsRequestAuthory.TRDCURRENCYCODE_JPY);

        // 国内使用予約域
        capsRequestAuthory.setLocalUsedResrvArea(setLocalUsedResrvAreaCapsPrm(
            getCreditTerminalEntity().getCompanyTerminalId(),
            String.valueOf(SequenceAccessorUtils.getLongNextSequence(getTenantSession(),
                Sequence.TERMINAL_SERIAL_NO)),
                StringFormatter.toInteger(getPayMode()),
            StringUtils.leftPad(StringUtils.EMPTY, 7, "0"),
            StringUtils.leftPad(StringUtils.EMPTY, 1),
            StringUtils.leftPad(StringUtils.EMPTY, 6),
            StringUtils.leftPad(StringUtils.EMPTY, 5),
            getPaymentType(StringFormatter.toInteger(getPayMode()),
                getInstallCount())));

        // カードネット拡張使用予約域
        String jcnExpResrvArea = getJcnExpResrvArea(mpiResponseEnrollVerify, webDealEntity);
        capsRequestAuthory.setJcnExpResrvArea(jcnExpResrvArea);

        return capsRequestAuthory;

    }

    /**
     * <p>
     * 共通リクエスト通信履歴テーブル更新。
     * </p>
     *
     * @param commonRequestHistoryEntity 共通リクエスト通信履歴
     */
    private void updateCommonRequestHistoryWeb(CommonRequestHistoryEntity commonRequestHistoryEntity) {

        // 共通リクエスト通信履歴
        CommonRequestHistoryDao commonHistoryRequestDao =
            new CommonRequestHistoryDao(getTenantSession());

        // 操作種別UID
        commonRequestHistoryEntity.setOperateTypeUid(OperateType.CREDIT_WEB_3D_SECURE_REGISTER_CONFIRM.getUid());
        // 共通リクエスト通信履歴テーブル更新
        commonHistoryRequestDao.update(commonRequestHistoryEntity);
    }
}

package jp.co.dnp.pssgw.payment.gw.service.paylogic.credit2;

import java.util.Date;
import java.util.List;

import jp.co.dnp.pssgw.payment.core.ApplicationResource;
import jp.co.dnp.pssgw.payment.core.db.dao.common.GinrenTerminalDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.RealDealDao;
import jp.co.dnp.pssgw.payment.core.db.entity.common.ClientCompanyEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.DepartmentEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.GinrenStoreSettingEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.GinrenTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.StoreEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.TerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.RealDealEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.RealDealHistoryEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.util.DBUtility;
import jp.co.dnp.pssgw.payment.core.util.DateUtility;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentConst;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentValidators;
import jp.co.dnp.pssgw.payment.gw.logger.PaymentLogger;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.CapsClient;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.exception.CapsClientException;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.exception.CapsClientParameterException;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.exception.CapsClientTimeoutException;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsLog;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestBase;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestGathering;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsResponseAuthory;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsResponseGathering;
import jp.co.dnp.pssgw.payment.gw.service.util.concurrent.ExecuteController;
import jp.co.dnp.pssgw.payment.gw.service.util.concurrent.Ticket;

import org.apache.commons.lang3.StringUtils;
import org.hibernate.HibernateException;
import org.hibernate.exception.ConstraintViolationException;

/**
 * <p>
 * 銀聯ロジッククラス。
 * </p>
 *
 * @author d317450
 */
public abstract class PaymentLogicGinren extends PaymentLogicRealCredit {

    /** 銀聯端末。 */
    private GinrenTerminalEntity ginrenTerminalEntity = null;

    /** 銀聯店舗設定。 */
    private GinrenStoreSettingEntity ginrenStoreSettingEntity = null;

    /** ロガー。 */
    private PaymentLogger logger =
        PaymentLogger.getLogger(PaymentLogicGinren.class);

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicGinren(DatabaseSession databaseSession) {
        super(databaseSession);
    }

    /**
     * <p>
     * 端末情報の存在チェック。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    protected void checkTerminalInfo(PaymentRequest paymentRequest) throws PaymentException {

        String terminalId = paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMINALID);
        GinrenTerminalDao ginrenTerimalDao = new GinrenTerminalDao(getCommonSession());

        List<Object[]> list = ginrenTerimalDao.findGinrenTerminalByTerminalId(terminalId);

        if (list == null || list.size() != 1) {
            throw new PaymentException(getCheckTerminalInfoErrorCode());
        }

        GinrenTerminalEntity ginrenTerminalEntity = (GinrenTerminalEntity) list.get(0)[0];
        setGinrenTerminalEntity(ginrenTerminalEntity);
        setGinrenStoreSettingEntity((GinrenStoreSettingEntity) list.get(0)[1]);
        setTerminalEntity((TerminalEntity) list.get(0)[2]);
        setStoreEntity((StoreEntity) list.get(0)[3]);
        setDepartmentEntity((DepartmentEntity) list.get(0)[4]);
        setClientCompanyEntity((ClientCompanyEntity) list.get(0)[5]);

        Date currentDay = DateUtility.getCurrentDay();
        // 端末.利用開始日が現在日時より後の場合
        if (ginrenTerminalEntity.getUseStartDay() != null
            && !(ginrenTerminalEntity.getUseStartDay().compareTo(currentDay) <= 0)) {
            throw new PaymentException(getCheckTerminalUseStartErrorCode());
        }

        // 端末.利用終了日が設定されていて、現在日時より前の場合
        if (ginrenTerminalEntity.getUseEndDay() != null
            && !(0 <= ginrenTerminalEntity.getUseEndDay().compareTo(currentDay))) {
            throw new PaymentException(getCheckTerminalUseEndErrorCode());
        }
    }

    /**
     * 銀聯端末エンティティを取得する。
     *
     * @return 銀聯端末エンティティ
     */
    public GinrenTerminalEntity getGinrenTerminalEntity() {
        return ginrenTerminalEntity;
    }

    /**
     * 銀聯端末エンティティを設定する。
     *
     * @param ginrenTerminalEntity 銀聯端末エンティティ
     */
    public void setGinrenTerminalEntity(GinrenTerminalEntity ginrenTerminalEntity) {
        this.ginrenTerminalEntity = ginrenTerminalEntity;
    }

    /**
     * 銀聯店舗設定エンティティを取得する。
     *
     * @return 銀聯店舗設定エンティティ
     */
    public GinrenStoreSettingEntity getGinrenStoreSettingEntity() {
        return ginrenStoreSettingEntity;
    }

    /**
     * 銀聯店舗設定エンティティを設定する。
     *
     * @param ginrenStoreSettingEntity 銀聯店舗設定エンティティ
     */
    public void setGinrenStoreSettingEntity(GinrenStoreSettingEntity ginrenStoreSettingEntity) {
        this.ginrenStoreSettingEntity = ginrenStoreSettingEntity;
    }

    /**
     * 接続モジュール 加盟店名／所在地。
     *
     * @return 加盟店名／所在地
     */
    protected String getMbrStoreNameAddr() {
        String memberStoreName = StringUtils.rightPad(getGinrenStoreSettingEntity().getMemberStoreName(),
            23);
        String addressTownName = StringUtils.rightPad(getGinrenStoreSettingEntity().getLocationCityName(),
            14);
        String mbrStoreNameAddr = memberStoreName + addressTownName + CapsRequestBase.COUNTRYCODE_JPY;

        return mbrStoreNameAddr;
    }

    /**
     * <p>
     * カード番号をDBに登録可能な値に変換する。
     * </p>
     *
     * @param pan カード番号
     * @return カード番号
     */
    protected String getSafePan(String pan) {
        String sPan = DBUtility.getSafeString(pan, PaymentValidators.Credit.PAN_GINREN);
        if (sPan.isEmpty()) {
            return null;
        }
        return sPan;
    }

    /**
     * <p>
     * 銀聯取引(売上（ギャザリング）、取消し（ギャザリング）)実行。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequestGathering 接続モジュールリクエスト
     * @param errCode エラーコード
     *            errCode[0] 同時実行超過エラー
     *            errCode[1] 接続モジュールタイムアウトエラー
     *            errCode[2] 接続モジュールエラー
     * @param paymentResponse 決済共通レスポンス
     * @param isCancel 取消取引フラグ
     * @return 接続モジュールレスポンス
     * @throws PaymentException 接続モジュールでエラーが発生した場合
     */
    protected CapsResponseGathering executeGathering(PaymentRequest paymentRequest,
        CapsRequestGathering capsRequestGathering,
        String[] errCode,
        PaymentResponse paymentResponse, boolean isCancel) throws PaymentException {

        CapsResponseGathering capsResponseGathering = null;
        Ticket ticket = null;
        ExecuteController cec = ApplicationResource.getInstance()
            .getCapsExecuteController();
        String resultCd = PaymentErrorCode.SUCCESS;
        try {
            // 同時実行処理権限を取得
            ticket = cec.newTicket(getClientCompanyUid());

            // コネクション管理のチェック
            if (ticket == null) {
                throw new PaymentException(errCode[0]);
            }

            // 取引履歴の挿入
            insertDealAndValidSameDeal(paymentRequest, capsRequestGathering);

            // 決済共通レスポンス設定(接続モジュールリクエスト)
            if (isCancel) {
                setResponseBeforeCallingExternalForCancel(capsRequestGathering,
                    paymentResponse);
            } else {
                setResponseBeforeCallingExternal(capsRequestGathering,
                    paymentResponse);
            }

            try {
                // 接続モジュールの呼び出し
                capsResponseGathering = callCapsGathering(paymentRequest, capsRequestGathering,
                        errCode, paymentResponse);

                // 結果コード
                if (!capsResponseGathering.isSuccess()) {
                    resultCd = capsResponseGathering.getResponseCode();
                }

            } catch (PaymentException e) {
                logger.log(e.getErrorCode(), e);
                resultCd = e.getErrorCode();
            }

            // 外部サービス通信エラー出力
            if (!safeInsertServiceCommErrorHis(capsRequestGathering, capsResponseGathering)) {
                resultCd = getDbErrorCd();
            }

            // クーポン付加
            setResponseCouponInfo(paymentRequest, paymentResponse);

            // 取引履歴の更新
            try {
                updateRealDealHistory(resultCd,
                    capsResponseGathering,
                    paymentResponse);
            } catch (HibernateException e) {
                logger.log(getDbErrorCd(), e);
                resultCd = getDbErrorCd();
            }

        } finally {
            // 同時実行処理権限を解放
            cec.releaseTicket(ticket);
        }

        // 決済共通レスポンス設定(接続モジュールレスポンス)
        if (isCancel) {
            setResponseCancelAfterCallingExternalGathering(capsResponseGathering,
                paymentResponse, resultCd);
        } else {
            setResponseAfterCallingExternal(capsResponseGathering,
                paymentResponse, resultCd);
        }

        return capsResponseGathering;
    }

    /**
     * <p>
     * 接続モジュールの呼び出し。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequestGathering 接続モジュールリクエスト
     * @param errCode エラーコード
     *            errCode[0] 同時実行超過エラー
     *            errCode[1] 接続モジュールタイムアウトエラー
     *            errCode[2] 接続モジュールエラー
     * @param paymentResponse 決済共通レスポンス
     * @return 接続モジュールレスポンス
     * @throws PaymentException 接続モジュールでエラーが発生した場合
     */
    protected CapsResponseGathering callCapsGathering(PaymentRequest paymentRequest,
        CapsRequestGathering capsRequestGathering,
        String[] errCode,
        PaymentResponse paymentResponse) throws PaymentException {

        CapsResponseGathering capsResponseGathering = null;
        try {
            // 銀聯売上
            CapsClient capsClient = new CapsClient();

            // JIS1またはJIS2情報が設定されている場合、CAPSリクエストから有効期限を除外する
            String jis1Info = paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS1INFO);
            String jis2Info = paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS2INFO);
            if (PaymentValidators.NOT_EMPTY.validate(jis1Info)
                || PaymentValidators.NOT_EMPTY.validate(jis2Info)) {
                capsRequestGathering.setExpirationDate(null);
            }

            logger.info("executeGathering commId: " + getCommId()
                + " request: " + CapsLog.createLog(capsRequestGathering));

            capsResponseGathering =
                capsClient.gathering(capsRequestGathering);

            logger.info("executeGathering commId: " + getCommId()
                + " response: " + CapsLog.createLog(capsResponseGathering));

            if (!capsResponseGathering.isSuccess()) {
                logger.log(new PaymentException(capsResponseGathering.getResponseCode()));
            }

        } catch (CapsClientParameterException e) {
            // 入力データ不正等が発生した場合
            throw new PaymentException(e.getErrorCode(), e);
        } catch (CapsClientTimeoutException e) {
            // タイムアウトエラーが発生した場合
            throw new PaymentException(errCode[1], e);
        } catch (CapsClientException e) {
            // 設定ファイル不正等が発生した場合
            throw new PaymentException(errCode[2], e);
        }

        return capsResponseGathering;
    }


    /**
     * <p>
     * 取引履歴の挿入及び同一取引情報のチェック。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequestGathering CAPS銀聯売上リクエスト
     * @throws PaymentException Exception 決済サービス例外
     */
    private void insertDealAndValidSameDeal(PaymentRequest paymentRequest,
        CapsRequestGathering capsRequestGathering) throws PaymentException {
        try {
            // トランザクションの開始
            beginTenantTransaction();

            // 取引履歴の挿入
            insertDealHistroy(paymentRequest, capsRequestGathering);

            // 対面取引の最終操作・対面取引履歴UID を更新
            RealDealDao realDealDao = new RealDealDao(getTenantSession());
            updateLockRealDeal(realDealDao, getRealDealEntity(), null, getRealDealHistoryEntity());

            // トランザクションのコミット
            commitTenantTransaction();

        } finally {
            // トランザクションのロールバック
            rollbackTenantTransaction();
        }

    }


    /**
     * <p>
     * 取引履歴の挿入(銀聯)。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequestGathering CAPS銀聯売上リクエスト
     * @throws PaymentException Exception 決済サービス例外
     */
    private void insertDealHistroy(PaymentRequest paymentRequest,
        CapsRequestGathering capsRequestGathering) throws PaymentException {

        // 取引履歴の挿入
        try {
            insertRealDealHistory(paymentRequest, capsRequestGathering);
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
     * 接続モジュールリクエストより決済共通レスポンスの任意項目設定（売上ギャザリング）。
     * </p>
     *
     * @param capsRequestGathering 接続モジュールリクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    private void setResponseBeforeCallingExternal(CapsRequestGathering capsRequestGathering,
        PaymentResponse paymentResponse) {

        // 被仕向会社コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.INDCCOMPCODE,
            capsRequestGathering.getIndcCompCode());

        // レシート印字用カード会社名
        // 取引履歴より決済共通レスポンスの項目設定
        setResponseFromDealHistory(paymentResponse);

        // 収集日
        paymentResponse.putValue(PaymentResponse.Keys.Credit.GATHERDATE,
            capsRequestGathering.getGatherDate());

        // 商品コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.CMDTCODE,
            capsRequestGathering.getCmdtCode());

        // 加盟店業種コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORETYPECODE,
            capsRequestGathering.getMbrStoreTypeCode());

        // 加盟店会社コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORECOMPCODE,
            capsRequestGathering.getMbrStoreCompCode());

        // 加盟店端末番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORETERMNO,
            capsRequestGathering.getMbrStoreTermNo());

        // 加盟店番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
            capsRequestGathering.getMbrStoreNo());
    }

    /**
     * <p>
     * 接続モジュールリクエストより決済共通レスポンスの任意項目設定（取消ギャザリング）。
     * </p>
     *
     * @param capsRequestGathering 接続モジュールリクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    private void setResponseBeforeCallingExternalForCancel(CapsRequestGathering capsRequestGathering,
        PaymentResponse paymentResponse) {

        if (getOriginalRealDealHistoryEntity() != null) {
            // 被仕向会社コード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.INDCCOMPCODE,
                getOriginalRealDealHistoryEntity().getDstCoCdMemStoreCoCd());

            // レシート印字用カード会社名
            paymentResponse.putValue(PaymentResponse.Keys.Credit.RECEIPTCOMPANYNAME,
                getOriginalRealDealHistoryEntity().getCreditCardCoEntity().getReceiptCreditCardCoName());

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

            // 収集日
            paymentResponse.putValue(PaymentResponse.Keys.Credit.GATHERDATE,
                getOriginalRealDealHistoryEntity().getCollectionDate());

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

        // 加盟店番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
            capsRequestGathering.getMbrStoreNo());
    }

    /**
     * <p>
     * 接続モジュールリクエストより決済共通レスポンスの任意項目設定。
     * </p>
     *
     * @param capsRequestGathering 接続モジュールリクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setResponseAuthBeforeCallingExternalGathering(CapsRequestGathering capsRequestGathering,
        PaymentResponse paymentResponse) {

        // 被仕向会社コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.INDCCOMPCODE,
            capsRequestGathering.getIndcCompCode());

        // 収集日
        paymentResponse.putValue(PaymentResponse.Keys.Credit.GATHERDATE,
            capsRequestGathering.getGatherDate());

        // 商品コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.CMDTCODE,
            capsRequestGathering.getCmdtCode());

        // 加盟店業種コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORETYPECODE,
            capsRequestGathering.getMbrStoreTypeCode());

        // 加盟店会社コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORECOMPCODE,
            capsRequestGathering.getMbrStoreCompCode());

        // 加盟店端末番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORETERMNO,
            capsRequestGathering.getMbrStoreTermNo());

        // 加盟店番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
            capsRequestGathering.getMbrStoreNo());
    }

    /**
     * <p>
     * 接続モジュールレスポンスより決済共通レスポンスの任意項目設定。
     * </p>
     *
     * @param capsResponseGathering 接続モジュールレスポンス
     * @param paymentResponse 決済共通レスポンス
     * @param resultCd 結果コード
     */
    private void setResponseAfterCallingExternal(CapsResponseGathering capsResponseGathering,
        PaymentResponse paymentResponse, String resultCd) {

        // 結果コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE, resultCd);

        if (capsResponseGathering != null) {

            // 取引金額 (※Capsレスポンスの項目より上書きする)
            paymentResponse.putValue(PaymentResponse.Keys.Credit.AMOUNT,
                capsResponseGathering.getAmount());

            // 精査日
            paymentResponse.putValue(PaymentResponse.Keys.Credit.SCRTDATE,
                capsResponseGathering.getScrtDate());

            // 承認コード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.APPROVECODE,
                capsResponseGathering.getApproveCode());

            // 加盟店番号
            paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
                capsResponseGathering.getMbrStoreNo());

            // 端末出力データ
            String termOutputData = capsResponseGathering.getTermOutputData();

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
                capsResponseGathering.getSta());

            // アクションコード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.ACTIONCD,
                capsResponseGathering.getActionCode());

            // 国内レスポンスコード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.DOMESTICRESPONSECD,
                capsResponseGathering.getLocalRespCode());
        }
    }

    /**
     * <p>
     * 接続モジュールレスポンスより決済共通レスポンスの任意項目設定。
     * </p>
     *
     * @param capsResponseGathering 接続モジュールレスポンス
     * @param paymentResponse 決済共通レスポンス
     * @param resultCd 結果コード
     */
    protected void setResponseCancelAfterCallingExternalGathering(CapsResponseGathering capsResponseGathering,
        PaymentResponse paymentResponse, String resultCd) {

        // 結果コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE, resultCd);

        if (capsResponseGathering != null) {

            // 精査日
            paymentResponse.putValue(PaymentResponse.Keys.Credit.SCRTDATE,
                capsResponseGathering.getScrtDate());

            // 承認コード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.APPROVECODE,
                capsResponseGathering.getApproveCode());

            // 加盟店番号
            paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
                capsResponseGathering.getMbrStoreNo());

            // 端末出力データ
            String termOutputData = capsResponseGathering.getTermOutputData();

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
                capsResponseGathering.getSta());

            // アクションコード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.ACTIONCD,
                capsResponseGathering.getActionCodeJcn());

            // 国内レスポンスコード
            paymentResponse.putValue(PaymentResponse.Keys.Credit.DOMESTICRESPONSECD,
                capsResponseGathering.getLocalRespCode());
        }
    }

    @Override
    protected void checkStateOriginalRealDeal(
        RealDealEntity realDealEntity,
        RealDealHistoryEntity originalRealDealHistoryEntity) throws PaymentException {

        // 各APIのエラーコードを取得
        String[] errCode = getValidateOriginalRealDealStateError();

        // ロック中でないか
        checkLockedOriginalRealDeal(realDealEntity, errCode[0]);

        // 元取引が最終成功操作であるか
        checkLastSuccessOperationRealDealHistory(realDealEntity, originalRealDealHistoryEntity, errCode[1]);

    }
}
