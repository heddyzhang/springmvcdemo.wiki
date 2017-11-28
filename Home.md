package jp.co.dnp.pssgw.payment.gw.service.paylogic.credit2.impl;

import java.util.ArrayList;
import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import jp.co.dnp.pssgw.payment.core.ApplicationResource;
import jp.co.dnp.pssgw.payment.core.FatalException;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.RealDealDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.RealDealHistoryDao;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.RealDealEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.RealDealHistoryEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.hibernate.SequenceAccessorUtils;
import jp.co.dnp.pssgw.payment.core.util.DBUtility;
import jp.co.dnp.pssgw.payment.core.util.DateUtility;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentConst;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentValidators;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CapFileExportStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CapFileStatus;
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
import jp.co.dnp.pssgw.payment.gw.service.paylogic.credit2.PaymentLogicGinren;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.CapsClient;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.exception.CapsClientException;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.exception.CapsClientParameterException;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.exception.CapsClientTimeoutException;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsLog;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestBase;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestCancelAdviceAuthory;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestCancelAdviceGathering;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsResponseCancelAdviceGathering;
import jp.co.dnp.pssgw.payment.gw.service.util.concurrent.ExecuteController;
import jp.co.dnp.pssgw.payment.gw.service.util.concurrent.Ticket;

import org.apache.commons.lang.ArrayUtils;
import org.apache.commons.lang3.StringUtils;
import org.hibernate.HibernateException;
import org.hibernate.exception.ConstraintViolationException;

/**
 * <p>
 * 要求取消ロジック。
 * </p>
 *
 * @author cC23281
 */
public final class PaymentLogicGinrenRequestCancelCapsImpl extends
    PaymentLogicGinren {

    /** 対面取引履歴用。 */
    private static final String ALL_SPACE4 = "    ";

    /** 対面取引履歴.対面取引状態用。 */
    private static final Map<Integer, Integer> REAL_DEAL_STATUS_MAPPING =
        new HashMap<>();

    static {
        // 売上（ギャザリング） ⇒ 売上取消
        REAL_DEAL_STATUS_MAPPING.put(OperateType.CREDIT_GATHERING.getUid(),
            RealDealStatus.CAPTURE_CANCEL.getUid());

        // 売上取消（ギャザリング） ⇒ 売上
        REAL_DEAL_STATUS_MAPPING.put(OperateType.CREDIT_GATHERING_CANCEL.getUid(),
            RealDealStatus.CAPTURE.getUid());
    }

    /** ロガー。 */
    private PaymentLogger logger =
        PaymentLogger.getLogger(PaymentLogicGinrenRequestCancelCapsImpl.class);

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicGinrenRequestCancelCapsImpl(DatabaseSession databaseSession) {
        super(databaseSession);
    }

    @Override
    protected String getDbErrorCd() {
        return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_DB_ERROR;
    }

    @Override
    protected PaymentType getPaymentType() {
        return PaymentType.CREDIT;
    }

    @Override
    protected PaymentWay getPaymentWay() {
        return PaymentWay.GINREN;
    }

    @Override
    protected OperateType getOperateType() {
        return OperateType.CREDIT_REQUEST_CANCEL;
    }

    @Override
    protected DealType getDealType() {
        return DealType.REQUEST_CANCEL;
    }

    @Override
    protected String getCheckTerminalInfoErrorCode() {
        return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_TERMINAL_NOT_EXIST;
    }

    @Override
    protected String getCheckTerminalUseStartErrorCode() {
        return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_TERMINAL_USE_START_INVALID;
    }

    @Override
    protected String getCheckTerminalUseEndErrorCode() {
        return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_TERMINAL_USE_END_INVALID;
    }

    @Override
    protected String getInsettDealHistoryUniqueConstraintErrorCode() {
        return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_UNIQUE_CONSTRAINT;
    }

    @Override
    protected void executeLogic(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) throws PaymentException {

        CapsRequestCancelAdviceGathering capsRequest = null;
        CapsResponseCancelAdviceGathering capsResponse = null;

        List<OperateType> operateTypeList = new ArrayList<OperateType>();
        operateTypeList.add(OperateType.CREDIT_GATHERING);
        operateTypeList.add(OperateType.CREDIT_GATHERING_CANCEL);

        // 元取引情報の存在チェック、状態チェック、物理ロック
        checkOriginalDealAndLockOriginalRealDeal(getPaymentWay(), paymentRequest);
        // 元取引情報の存在チェック、状態チェック
        checkOriginalDeal(paymentRequest, operateTypeList);

        // 接続モジュールのリクエスト作成
        capsRequest =
            createCapsRequestCancelAdviceGathering(paymentRequest,
                getOriginalRealDealHistoryEntity());

        // 同時実行チケットゲット
        Ticket ticket = null;
        ExecuteController cec = ApplicationResource.getInstance().getCapsExecuteController();
        String resultCd = PaymentErrorCode.SUCCESS;
        try {
            // 同時実行処理権限を取得
            ticket = cec.newTicket(getClientCompanyUid());

            // コネクション管理のチェック
            if (ticket == null) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_TICKET_NOT_GET);
            }

            // 取引履歴の挿入
            insertDealAndValidSameDeal(paymentRequest, capsRequest, getOriginalRealDealHistoryEntity());

            // 決済共通レスポンス設定(接続モジュールリクエスト)
            setResponseBeforeCallingExternal(getOriginalRealDealHistoryEntity(), capsRequest, paymentResponse);

            try {
                // 接続モジュールの呼び出し
                capsResponse = executeCancelAdviceGathering(paymentRequest,
                    paymentResponse,
                    capsRequest,
                    getOriginalRealDealHistoryEntity());

                // 結果コード
                if (!capsResponse.isSuccess()) {
                    resultCd = capsResponse.getResponseCode();
                }

            } catch (PaymentException e) {
                resultCd = e.getErrorCode();
            }

            // 外部サービス通信エラー出力
            if (!safeInsertServiceCommErrorHis(capsRequest, capsResponse)) {
                resultCd = getDbErrorCd();
            }

            // 取引履歴の更新
            try {
                updateRealDealHistory(resultCd, capsResponse, paymentResponse);
            } catch (HibernateException e) {
                logger.log(getDbErrorCd(), e);
                resultCd = getDbErrorCd();
            }

        } finally {
            // 同時実行処理権限を解放
            cec.releaseTicket(ticket);
        }

        // 決済共通レスポンス設定(接続モジュールレスポンス)
        setResponseAfterCallingExternalForRequestCancel(capsResponse,
            paymentResponse, resultCd);

    }

    @Override
    protected void initPaymentResponse(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {

        setResponseMandatoryForRequestCancel(paymentRequest, paymentResponse);

    }

    @Override
    protected String validateParam(PaymentRequest paymentRequest) {

        // 必須チェック
        // <決済共通リクエスト.伝票番号>が未入力である場合
        String saleNum =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.SALENUM);
        if (!PaymentValidators.NOT_EMPTY.validate(saleNum)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_SALENUM_EMPTY;
        }

        // <決済共通リクエスト.端末処理通番>が未入力である場合
        String termProcNo =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMPROCNO);
        if (!PaymentValidators.NOT_EMPTY.validate(termProcNo)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_TERMPROCNO_EMPTY;
        }

        // <決済共通リクエスト.現地取引日時>が未入力である場合
        String localDealDate =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE);
        if (!PaymentValidators.NOT_EMPTY.validate(localDealDate)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_LOCALDEALDATE_EMPTY;
        }

        // <決済共通リクエスト.元取引日>が未入力である場合
        String dealDateCanceled = paymentRequest.getValue(PaymentRequest.Keys.Credit.DEALDATECANCELED);
        if (!PaymentValidators.NOT_EMPTY.validate(dealDateCanceled)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_DEALDATECANCELED_EMPTY;
        }

        // <決済共通リクエスト.元端末識別番号(TID)>が未入力である場合
        String terminalIdCanceled =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMINALIDCANCELED);
        if (!PaymentValidators.NOT_EMPTY.validate(terminalIdCanceled)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_TERMINALIDCANCELED_EMPTY;
        }

        // 桁数チェック
        // <決済共通リクエスト.伝票番号>の桁数が範囲外である場合
        if (!PaymentValidators.Credit2.SALENUM_REAL.validateLength(saleNum)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_SALENUM_LENGTH;
        }

        // <決済共通リクエスト.支払区分>の桁数が範囲外である場合
        String payMode =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE);
        if (StringUtils.isNotEmpty(payMode)) {
            if (!PaymentValidators.Credit2.PAYMODE.validateLength(payMode)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_PAYMODE_LENGTH;
            }
        }

        // <決済共通リクエスト.取引金額>の桁数が範囲外である場合
        String amount =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT);
        if (StringUtils.isNotEmpty(amount)) {
            if (!PaymentValidators.Credit2.AMOUNT.validateLength(amount)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_AMOUNT_LENGTH;
            }
        }

        // <決済共通リクエスト.カード番号>の桁数が範囲外である場合
        String cardNo = paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN);
        if (StringUtils.isNotEmpty(cardNo)) {
            if (!PaymentValidators.Credit2.PAN_GINREN.validateLength(cardNo)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_CARDNO_LENGTH;
            }
        }

        // <決済共通リクエスト.有効期限>の桁数が範囲外である場合
        String exPirationDate =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.EXPIRATIONDATE);
        if (StringUtils.isNotEmpty(exPirationDate)) {
            if (!PaymentValidators.Credit2.EXPIRATIONDATE.validateLength(exPirationDate)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_EXPIRATIONDATE_LENGTH;
            }
        }

        // <決済共通リクエスト.JIS1情報>の桁数が範囲外である場合
        String jis1Info =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS1INFO);
        if (StringUtils.isNotEmpty(jis1Info)) {
            if (!PaymentValidators.Credit2.JIS1INFO.validateLength(jis1Info)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_JIS1INFO_LENGTH;
            }
        }

        // <決済共通リクエスト.JIS2情報>の桁数が範囲外である場合
        String jis2Info =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS2INFO);
        if (StringUtils.isNotEmpty(jis2Info)) {
            if (!PaymentValidators.Credit2.JIS2INFO.validateLength(jis2Info)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_JIS2INFO_LENGTH;
            }
        }

        // <決済共通リクエスト.端末処理通番>の桁数が範囲外である場合
        if (!PaymentValidators.Credit2.TERMPROCNO.validateLength(termProcNo)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_TERMPROCNO_LENGTH;
        }

        // <決済共通リクエスト.決済連動用ユニーク番号>の桁数が範囲外である場合
        String settlementInterlockingUniqueNo =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO);
        if (StringUtils.isNotEmpty(settlementInterlockingUniqueNo)) {
            if (!PaymentValidators.Credit2.SETTLEMENTINTERLOCKINGUNIQUENO.validateLength(
                settlementInterlockingUniqueNo)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_SETTLEMENTINTERLOCKINGUNIQUENO_LENGTH;
            }
        }

        // <決済共通リクエスト.POSレシート番号>の桁数が範囲外である場合
        String posReceiptNo =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO);
        if (!PaymentValidators.Credit2.POSRECEIPTNO.validateLength(posReceiptNo)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_POSRECEIPTNO_LENGTH;
        }

        // <決済共通リクエスト.現地取引日時>の桁数が範囲外である場合
        if (!PaymentValidators.Credit2.LOCALDEALDATE.validateLength(localDealDate)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_LOCALDEALDATE_LENGTH;
        }

        // <決済共通リクエスト.元取引日>の桁数が範囲外である場合
        if (StringUtils.isNotEmpty(dealDateCanceled)) {
            if (!PaymentValidators.Credit2.DEALDATECANCELED.validateLength(dealDateCanceled)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_DEALDATECANCELED_LENGTH;
            }
        }

        // <決済共通リクエスト.元端末識別番号(TID)>の桁数が範囲外である場合
        if (!PaymentValidators.Credit2.TERMINALIDCANCELED.validateLength(terminalIdCanceled)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_TERMINALIDCANCELED_LENGTH;
        }

        // <決済共通リクエスト.元承認番号>の桁数が範囲外である場合
        String approveNoCanceled =
            paymentRequest.getValue(PaymentRequest.Keys.Credit.APPROVENOCANCELED);
        if (StringUtils.isNotEmpty(approveNoCanceled)) {
            if (!PaymentValidators.Credit2.APPROVENOCANCELED.validateLength(approveNoCanceled)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_APPROVENOCANCELED_LENGTH;
            }
        }

        // 属性チェック
        // <決済共通リクエスト.伝票番号>の属性が想定外である場合
        if (!PaymentValidators.Credit2.SALENUM_REAL.validate(saleNum)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_SALENUM_TYPE;
        }

        // <決済共通リクエスト.支払区分>の属性が想定外である場合
        if (StringUtils.isNotEmpty(payMode)) {
            if (!PaymentValidators.Credit2.PAYMODE.validate(payMode)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_PAYMODE_TYPE;
            }
        }

        // <決済共通リクエスト.取引金額>の属性が想定外である場合
        if (StringUtils.isNotEmpty(amount)) {
            if (!PaymentValidators.Credit2.AMOUNT.validate(amount)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_AMOUNT_TYPE;
            }
        }

        // <決済共通リクエスト.カード番号>の属性が想定外である場合
        if (StringUtils.isNotEmpty(cardNo)) {
            if (!PaymentValidators.Credit2.PAN_GINREN.validate(cardNo)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_CARDNO_TYPE;
            }
        }

        // <決済共通リクエスト.有効期限>の属性が想定外である場合
        if (StringUtils.isNotEmpty(exPirationDate)) {
            if (!PaymentValidators.Credit2.EXPIRATIONDATE.validate(exPirationDate)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_EXPIRATIONDATE_TYPE;
            }
        }

        // <決済共通リクエスト.JIS1情報>の属性が想定外である場合
        if (StringUtils.isNotEmpty(jis1Info)) {
            if (!PaymentValidators.Credit2.JIS1INFO.validate(jis1Info)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_JIS1INFO_TYPE;
            }
        }

        // <決済共通リクエスト.JIS2情報>の属性が想定外である場合
        if (StringUtils.isNotEmpty(jis2Info)) {
            if (!PaymentValidators.Credit2.JIS2INFO.validate(jis2Info)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_JIS2INFO_TYPE;
            }
        }

        // <決済共通リクエスト.端末処理通番>の属性が想定外である場合
        if (!PaymentValidators.Credit2.TERMPROCNO.validate(termProcNo)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_TERMPROCNO_TYPE;
        }

        // <決済共通リクエスト.決済連動用ユニーク番号>の属性が想定外である場合
        if (StringUtils.isNotEmpty(settlementInterlockingUniqueNo)) {
            if (!PaymentValidators.Credit2.SETTLEMENTINTERLOCKINGUNIQUENO.validate(settlementInterlockingUniqueNo)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_SETTLEMENTINTERLOCKINGUNIQUENO_TYPE;
            }
        }

        // <決済共通リクエスト.POSレシート番号>の属性が想定外である場合
        if (!PaymentValidators.Credit2.POSRECEIPTNO.validate(posReceiptNo)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_POSRECEIPTNO_TYPE;
        }

        // <決済共通リクエスト.現地取引日時>の属性が想定外である場合
        if (!PaymentValidators.Credit2.LOCALDEALDATE.validate(localDealDate)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_LOCALDEALDATE_TYPE;
        }

        // <決済共通リクエスト.元取引日>の属性が想定外である場合
        if (StringUtils.isNotEmpty(dealDateCanceled)) {
            if (!PaymentValidators.Credit2.DEALDATECANCELED.validate(dealDateCanceled)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_DEALDATECANCELED_TYPE;
            }
        }

        // <決済共通リクエスト.元端末識別番号(TID)>の属性が想定外である場合
        if (!PaymentValidators.Credit2.TERMINALIDCANCELED.validate(terminalIdCanceled)) {
            return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_TERMINALIDCANCELED_TYPE;
        }

        // <決済共通リクエスト.元承認番号>の属性が想定外である場合
        if (StringUtils.isNotEmpty(approveNoCanceled)) {
            if (!PaymentValidators.Credit2.APPROVENOCANCELED.validate(approveNoCanceled)) {
                return PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_REQUEST_APPROVENOCANCELED_TYPE;
            }
        }

        return PaymentErrorCode.SUCCESS;
    }

    @Override
    protected void checkStateOriginalRealDeal(
        RealDealEntity realDealEntity,
        RealDealHistoryEntity originalRealDealHistoryEntity) throws PaymentException {

        // 各APIのエラーコードを取得
        String[] errCode = getValidateOriginalRealDealStateError();

        // ロック中でないか
        checkLockedOriginalRealDeal(realDealEntity, errCode[0]);

    }

    @Override
    protected void checkStateOriginalRealDealHistory(
        RealDealEntity realDealEntity,
        RealDealHistoryEntity originalRealDealHistoryEntity,
        PaymentRequest paymentRequest, List<OperateType> operateTypeList) throws PaymentException {

        // 各APIのエラーコードを取得
        String[] errCode = getValidateOriginalRealDealHistoryStateError();

        // 元取引情報の操作種別が対象の操作種別であるか
        checkOperateType(originalRealDealHistoryEntity.getOperateTypeUid(),
            operateTypeList, errCode[0]);

        // 元取引情報の登録日時が要求取消可能時間内であるか
        checkRegisteredDate(originalRealDealHistoryEntity.getRegisteredDate(), errCode[1]);

        // 元取引がすでに取消済みでないか
        checkRevokeFlg(originalRealDealHistoryEntity.getRrevokeFlg(), errCode[2]);

        // 元取引が最終操作であるか
        checkLastOpeRealDeal(originalRealDealHistoryEntity.getRealDealHistoryUid(),
            realDealEntity.getLastOperationRealDealHistoryEntity(), errCode[3]);

        // 元取引のCAPS送信済みフラグが正しく挿入されているか
        checkCapsSentFlg(originalRealDealHistoryEntity.getCapsSentFlg());

        // 元取引の対面取引履歴情報の保持
        setOriginalRealDealHistoryEntity(originalRealDealHistoryEntity);
    }

    /**
     * <p>
     * 要求取消の決済共通レスポンス。
     * </p>
     *
     * @param originalRealDealHistory 元取引履歴情報
     * @param capsRequest 接続モジュールリクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    private void setResponseBeforeCallingExternal(RealDealHistoryEntity originalRealDealHistory,
        CapsRequestCancelAdviceGathering capsRequest,
        PaymentResponse paymentResponse) {

        // 被仕向会社コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.INDCCOMPCODE,
            capsRequest.getIndcCompCode());

        // 加盟店会社コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORECOMPCODE,
            capsRequest.getMbrStoreCompCode());

        // 加盟店端末番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORETERMNO,
            capsRequest.getMbrStoreTermNo());

        // 加盟店番号
        paymentResponse.putValue(PaymentResponse.Keys.Credit.MBRSTORENO,
            capsRequest.getMbrStoreNo());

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
        CapsRequestCancelAdviceGathering capsRequest,
        RealDealHistoryEntity originalRealDealHistory) throws PaymentException {
        try {
            // トランザクションの開始
            beginTenantTransaction();

            // 取引履歴の挿入
            insertDealHistroy(paymentRequest, capsRequest, originalRealDealHistory);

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
     * 取引履歴の挿入。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param capsRequest CAPS障害取消アドバイスリクエスト
     * @param originalRdhEntity 元取引履歴情報
     * @throws PaymentException Exception 決済サービス例外
     */
    private void insertDealHistroy(PaymentRequest paymentRequest,
        CapsRequestCancelAdviceGathering capsRequest,
        RealDealHistoryEntity originalRealDealHistory) throws PaymentException {

        // 取引履歴の挿入
        try {
            insertRealDealHistory(paymentRequest, originalRealDealHistory, capsRequest);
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
     * CAPSモジュールの呼出し。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     * @param capsRequest CAPS障害取消アドバイスリクエスト
     * @param originalRealDealHistory 元取引履歴情報
     * @return CAPS障害取消アドバイスレスポンス
     * @throws PaymentException Exception 決済サービス例外
     */
    private CapsResponseCancelAdviceGathering executeCancelAdviceGathering(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse,
        CapsRequestCancelAdviceGathering capsRequest,
        RealDealHistoryEntity originalRealDealHistory) throws PaymentException {

        CapsResponseCancelAdviceGathering capsResponse = null;
        try {
            // CAPS接続モジュール
            CapsClient capsClient = new CapsClient();

            logger.info("executeCancelAdviceGathering commId: "
                + getCommId() + " request: " + CapsLog.createLog(capsRequest));

            // 銀聯カード・障害取消アドバイスを呼び出す
            capsResponse = capsClient.cancelAdviceGathering(capsRequest);

            logger.info("executeCancelAdviceGathering commId: "
                + getCommId() + " response: " + CapsLog.createLog(capsResponse));

            if (!capsResponse.isSuccess()) {
                logger.log(new PaymentException(capsResponse.getResponseCode()));
            }
        } catch (CapsClientParameterException e) {
            // 入力データ不正等が発生した場合
            throw new PaymentException(e.getErrorCode(), e);
        } catch (CapsClientTimeoutException e) {
            // タイムアウトエラーが発生した場合
            throw new PaymentException(PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_CAPS_TIMEOUT,
                e.getMessage(), e);
        } catch (CapsClientException e) {
            // 設定ファイル不正、入力データ不正等が発生した場合
            throw new PaymentException(PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_CAPS_ERROR,
                e.getMessage(), e);
        }

        return capsResponse;
    }

    /**
     * <p>
     * 要求取消のCapsリクエスト。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param motoEntity 元取引履歴情報
     * @return 障害取消アドバイスのリクエスト
     * @throws PaymentException Exception
     */
    private CapsRequestCancelAdviceGathering createCapsRequestCancelAdviceGathering(PaymentRequest paymentRequest,
        RealDealHistoryEntity motoEntity) throws PaymentException {

        CapsRequestCancelAdviceGathering capsRequest =
            new CapsRequestCancelAdviceGathering();

        // 宛先センターＩＤ
        capsRequest.setCenterCode(getCenterCode());

        // 被仕向会社コード(元取引履歴)
        capsRequest.setIndcCompCode(motoEntity.getDstCoCdMemStoreCoCd());

        // 仕向区分
        capsRequest.setDestType(CapsRequestBase.CENTER_DEAL_DEST_AGENT);

        // 会員番号(元取引履歴)
        capsRequest.setCardNo(decryptPan(motoEntity.getCardNoEncryption()));

        // プロセシングコード(元取引履歴)
        capsRequest.setProcessingCode(String.valueOf(motoEntity.getProcessingCd()));

        Integer dealAmount;
        Integer dealAmountRequest = motoEntity.getDealAmountRequest();
        Integer dealAmountResponse = motoEntity.getDealAmountResponse();
        if (dealAmountResponse == null) {
            if (dealAmountRequest == null) {
                // 取引金額（要求）が未設定の場合（業務的には発生しない）
                throw new FatalException("DEAL_AMOUNT_REQUEST is null");
            }
            dealAmount = Math.abs(dealAmountRequest);
        } else {
            dealAmount = dealAmountResponse;
        }
        // 取引金額(元取引履歴)
        capsRequest.setAmount(String.valueOf(dealAmount));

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

        // ファンクションコード
        capsRequest.setFunctionCode(CapsRequestCancelAdviceGathering.FUNCTIONCODE_GINREN_REQUEST_CANCEL);

        // メッセージ理由コード
        capsRequest.setMsgReasonCode(CapsRequestBase.MSG_REASON_CODE_DEFAULT);

        // 精査日
        capsRequest.setScrtDate(motoEntity.getCheckDay());

        // オリジナル金額(元取引履歴)
        capsRequest.setOriginalAmount(String.valueOf(dealAmount));

        // 加盟店会社コード(元取引履歴)
        capsRequest.setMbrStoreCompCode(motoEntity.getMemberStoreCompanyCd());

        // JIS1情報
        capsRequest.setjIS1Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS1INFO));

        // 承認コード(元取引履歴)
        capsRequest.setApproveCode(motoEntity.getAuthorizationCd());

        // 加盟店端末番号(元取引履歴)
        capsRequest.setMbrStoreTermNo(motoEntity.getMemberStoreTerminalNo());

        // 加盟店番号(元取引履歴)
        capsRequest.setMbrStoreNo(motoEntity.getMemberStoreNo());

        // 加盟店名／所在地
        capsRequest.setMbrStoreNameAddr(getMbrStoreNameAddr());

        // JIS2情報
        capsRequest.setjIS2Info(paymentRequest.getValue(PaymentRequest.Keys.Credit.JIS2INFO));

        // 取引通貨コード
        capsRequest.setTrdCurrencyCode(CapsRequestBase.TRDCURRENCYCODE_JPY);

        // オリジナルデータエレメント(元取引履歴)
        String orgDataElement = CapsRequestCancelAdviceAuthory.toOrgDataElement("1200",
            motoEntity.getSystemsTraceAuditNumber(),
            DateUtility.formatYYMMDDHHMMSS(motoEntity.getLocalDealDateDealDate()),
            motoEntity.getMemberStoreCompanyCd());
        capsRequest.setOrgDataElement(orgDataElement);

        // 国内使用予約域(元取引履歴)
        String strCapsPrmLocalUsedResrvArea =
            createCapsRequestPrmLocalUsedResrvArea(paymentRequest,
                motoEntity);
        capsRequest.setLocalUsedResrvArea(strCapsPrmLocalUsedResrvArea);

        return capsRequest;
    }

    /**
     * <p>
     * 取引履歴の挿入。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param realDealHistoryEntity 元取引履歴情報
     * @param capsRequest CAPS障害取消アドバイスリクエスト
     * @return 取引履歴情報
     * @throws PaymentException 決済サービス例外
     */
    private void insertRealDealHistory(PaymentRequest paymentRequest,
        RealDealHistoryEntity realDealHistoryEntity,
        CapsRequestCancelAdviceGathering capsRequest) throws PaymentException {

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        RealDealHistoryEntity entity = new RealDealHistoryEntity();
        RealDealHistoryDao dao = new RealDealHistoryDao(getTenantSession());

        // 端末識別番号(TID)
        entity.setTerminalIdNoTid(DBUtility.getSafeStringOfNull(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMINALID),
            PaymentValidators.Credit2.TERMINALID));
        // 端末送信時刻
        entity.setTerminalSendDate(DBUtility.getSafeDateOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.TRADEDATE),
            PaymentValidators.Credit2.TRADEDATE,
            DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));
        // 取引金額（要求）
        entity.setDealAmountRequest(realDealHistoryEntity.getDealAmountRequest());
        // 有効期限
        entity.setExpirationDate(realDealHistoryEntity.getExpirationDate());
        // POSデータコード
        entity.setPosDataCd(null);
        // 国内使用予約域－端末処理通番
        entity.setDomesticTerminalSerialNo(DBUtility.getSafeStringOfNull(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));
        // 国内使用予約域－税・その他
        entity.setDomesticTaxOther(realDealHistoryEntity.getDomesticTaxOther());
        // 国内使用予約域－承認番号
        entity.setDomesticAuthorizationNo(null);
        // 国内使用予約域－伝票番号
        entity.setDomesticPaymentNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
            PaymentRequest.Keys.Credit.SALENUM),
            PaymentValidators.Credit2.SALENUM_REAL));
        // 国内使用予約域－支払方法（分割回数）
        entity.setDomesticPayInstallmentCnt(realDealHistoryEntity.getDomesticPayInstallmentCnt());
        // 国内使用予約域－支払方法（支払開始月）
        entity.setDomesticPayStartMonth(realDealHistoryEntity.getDomesticPayStartMonth());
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
        entity.setCollectionDate(null);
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
            entity.setPayLinkUniqueNo(
                DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                PaymentValidators.Credit2.SETTLEMENTINTERLOCKINGUNIQUENO));
        }
        // POS番号
        entity.setPosNo(null);
        // POSレシート番号
        entity.setPosReceiptNo(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO),
                PaymentValidators.Credit2.POSRECEIPTNO));
        // 予備（要求）
        entity.setReserveRequest(DBUtility.getSafeStringOfNull(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.OTHER), PaymentValidators.Credit2.OTHER));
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
        entity.setItemCd(ALL_SPACE4);
        // ファンクションコード
        entity.setFunctionCd(Integer.valueOf(capsRequest.getFunctionCode()));
        // 加盟店業種コード
        entity.setMemberStoreCategoryCd(ALL_SPACE4);
        // 加盟店会社コード
        entity.setMemberStoreCompanyCd(capsRequest.getMbrStoreCompCode());
        // 加盟店端末番号
        entity.setMemberStoreTerminalNo(capsRequest.getMbrStoreTermNo());
        // 加盟店番号
        entity.setMemberStoreNo(capsRequest.getMbrStoreNo());
        // ICカード関連データ長
        entity.setIcCreditCardRelatedSize(null);
        // ICカード関連データ
        entity.setIcCreditCardRelatedData(null);
        // オリジナルデータエレメント
        entity.setOriginalDataElement(capsRequest.getOrgDataElement());
        // 国内使用予約域－端末識別番号
        entity.setDomesticTerminalIdNo(CapsRequestBase.getTerminalIdNo(
            capsRequest.getLocalUsedResrvArea()));
        // カードネット拡張使用域－取消用元取引銀聯番号（C03）
        entity.setCardnetRevGinrenNo(null);
        // カードネット拡張使用域－取消用元取引銀聯処理日時（C04)
        entity.setCardnetRevGinrenProcDate(null);
        // カードネット拡張使用域－取消用元取引承認番号（C05）
        entity.setCardnetRevGinrenAuthNo(null);
        // レスポンスコード
        entity.setResponseCd(null);
        // アクションコード
        entity.setActionCd(null);
        // 取引金額（応答）
        entity.setDealAmountResponse(null);
        // システムトレースオーディトナンバ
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
        entity.setOriginalRealDealHistUid(realDealHistoryEntity.getRealDealHistoryUid());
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
        // レジクーポン企画番号1
        entity.setCouponPromotionNo1(null);
        // レジクーポン企画番号2
        entity.setCouponPromotionNo2(null);
        // レジクーポン企画番号3
        entity.setCouponPromotionNo3(null);
        // レジクーポン企画番号4
        entity.setCouponPromotionNo4(null);
        // レジクーポン企画番号5
        entity.setCouponPromotionNo5(null);
        // レジクーポン企画番号6
        entity.setCouponPromotionNo6(null);
        // レジクーポン企画番号7
        entity.setCouponPromotionNo7(null);
        // レジクーポン企画番号8
        entity.setCouponPromotionNo8(null);
        // レジクーポン企画番号9
        entity.setCouponPromotionNo9(null);
        // レジクーポン企画番号10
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
        // 決済手段UID
        entity.setPaymentWayUid(PaymentWay.GINREN.getUid());
        // 決済種別UID
        entity.setPaymentTypeUid(PaymentType.CREDIT.getUid());
        // 取引結果状態UID
        entity.setDealResultStatusUid(DealResultStatus.OPERATING.getUid());
        // 売上ファイル状態UID
        entity.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
        // 売上ファイル送信状態UID
        entity.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
        // 支払区分UID
        entity.setCreditPaymentTypeUid(realDealHistoryEntity.getCreditPaymentTypeUid());
        // 対面取引状態UID
        entity.setRealDealStatusUid(REAL_DEAL_STATUS_MAPPING.get(realDealHistoryEntity.getOperateTypeUid()));
        // 取引種別UID
        entity.setDealTypeUid(DealType.REQUEST_CANCEL.getUid());
        // 操作種別UID
        entity.setOperateTypeUid(OperateType.CREDIT_REQUEST_CANCEL.getUid());
        // カード会社UID
        entity.setCreditCardCoEntity(realDealHistoryEntity.getCreditCardCoEntity());
        // 提携カードUID
        entity.setAffiliatedCardEntity(realDealHistoryEntity.getAffiliatedCardEntity());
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
        entity.setRealDealUid(realDealHistoryEntity.getRealDealUid());
        // CAPS送信済フラグ
        entity.setCapsSentFlg(realDealHistoryEntity.getCapsSentFlg());
        // 要求取消フラグ
        entity.setRevokeFlg(false);
        // IC対応端末区分
        entity.setIcTerminalType(null);

        // （SYS）登録日時
        entity.setRegisteredDate(now);
        // （SYS）登録ユーザUID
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
     * 取引履歴の更新。
     * </p>
     *
     * @param resultCd 結果コード
     * @param capsResponse 接続モジュールレスポンス
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 決済サービス例外
     */
    private void updateRealDealHistory(String resultCd,
        CapsResponseCancelAdviceGathering capsResponse,
        PaymentResponse paymentResponse) throws PaymentException {

        try {
            beginTenantTransaction();

            // 対面取引操作の物理ロックのため《対面取引》を参照する
            getLockRealDeal();

            RealDealHistoryEntity entity = getRealDealHistoryEntity();
            RealDealHistoryDao dao = new RealDealHistoryDao(getTenantSession());

            if (capsResponse != null) {

                // 業務コード
                if (StringUtils.isNotEmpty(capsResponse.getBusinessCode())) {
                    entity.setBizCd(Integer.parseInt(capsResponse.getBusinessCode()));
                }
                // 加盟店番号
                entity.setMemberStoreNo(capsResponse.getMbrStoreNo());
                // レスポンスコード
                entity.setResponseCd(capsResponse.getResponseCode());
                // アクションコード
                if (StringUtils.isNotEmpty(capsResponse.getActionCode())) {
                    entity.setActionCd(Integer.parseInt(capsResponse.getActionCode()));
                }
                // 取引金額（応答）
                if (StringUtils.isNotEmpty(capsResponse.getAmount())) {
                    entity.setDealAmountResponse(Integer.parseInt(capsResponse.getAmount()));
                }
                // システムトレースオーディトナンバ
                entity.setSystemsTraceAuditNumber(capsResponse.getSta());
                // 精査日
                entity.setCheckDay(capsResponse.getScrtDate());
                // リトリーバルリファレンスナンバ
                entity.setRetrievalRefNumber(capsResponse.getRtRefNo());
                // 承認コード
                entity.setAuthorizationCd(capsResponse.getApproveCode());
                // アクションコード（JCN）
                if (StringUtils.isNotEmpty(capsResponse.getActionCodeJcn())) {
                    entity.setActionCdJcn(Integer.parseInt(capsResponse.getActionCodeJcn()));
                }
                // 国内レスポンスコード
                entity.setDomesticResponseCd(capsResponse.getLocalRespCode());
                // オーソリ判定センターID
                entity.setAuthoriDecisionCenterId(capsResponse.getAuthJudgeCenterID());
                // 個社使用予約域
                entity.setCompanyUseReserveArea(capsResponse.getComUsedResrvArea());
                // 予備（応答）
                entity.setReserveResponse(DBUtility.getSafeStringOfNull(paymentResponse.getValue(
                    PaymentResponse.Keys.Credit.OTHER),
                    PaymentValidators.Credit2.OTHER));
            }

            if (capsResponse != null && capsResponse.isSuccess()) {
                // 取引結果状態UID
                entity.setDealResultStatusUid(DealResultStatus.SUCCESS.getUid());
            } else {
                // 取引結果種別
                entity.setDealResultType(DealResultType.ERROR.getCode());
                // 取引結果状態UID
                entity.setDealResultStatusUid(DealResultStatus.ERROR.getUid());
            }

            // 結果コード
            entity.setResultCd(resultCd);

            // 更新日時
            entity.setModifiedDate(DateUtility.getCurrentDate());
            // 更新ユーザ
            entity.setModifyUserEntity(getClientCompanyUser());

            dao.update(entity);

            // 通信履歴の出力（端末-GW間[応答]）のため保持する。
            setRealDealHistoryEntity(entity);

            // 接続モジュールから正情応答が返却された場合に更新
            if (capsResponse != null && capsResponse.isSuccess()) {
                // 元対面取引の更新
                updateOriginalRealDealHistory();
            }

            // 対面取引がロック済みの場合、ロックフラグを解除する。
            updateUnLockRealDeal(getRealDealEntity(), getRealDealHistoryEntity());

            commitTenantTransaction();
        } finally {
            rollbackTenantTransaction();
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

    /**
     * <p>
     * 元取引の取引履歴の更新。
     * </p>
     */
    protected void updateOriginalRealDealHistory() {

        RealDealHistoryDao dao = new RealDealHistoryDao(getTenantSession());
        // 元取引情報の取得
        RealDealHistoryEntity entity = getOriginalRealDealHistoryEntity();

        // 要求取消フラグ
        entity.setRevokeFlg(true);

        // 更新日時
        entity.setModifiedDate(DateUtility.getCurrentDate());
        // 更新ユーザ
        entity.setModifyUserEntity(getClientCompanyUser());

        dao.update(entity);
    }

    @Override
    protected String[] getValidateOptionalItemError() {
        return new String[]{
            PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_DEAL_CARDNO_MISMATCH,
            PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_DEAL_AMOUNT_MISMATCH,
            PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_DEAL_EXPIRATIONDATE_MISMATCH,
            PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_DEAL_PAYMODE_MISMATCH,
            PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_DEAL_APPROVENOCANCELED_MISMATCH
        };
    }

    @Override
    protected String[] getValidateOriginalRealDealHistoryExistError() {
        return new String[]{
            PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_DEAL_HISTORY_INFO_COUNT0,
            PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_DEAL_HISTORY_INFO_COUNT2
        };
    }

    @Override
    protected String[] getValidateOriginalRealDealStateError() {
        return new String[]{
            PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_DEAL_LOCKED
        };
    }

    @Override
    protected String[] getValidateOriginalRealDealHistoryStateError() {
        return new String[]{
            PaymentErrorCode.Credit.ERR_GINREN_REQUEST_CANCEL_RESULT_CODE_OR_RESULT_STATUS_NOT_MACTH,
            PaymentErrorCode.Credit.ERR_REQUEST_CANCEL_CANCELLABLE_TIME_OVER,
            PaymentErrorCode.Credit.ERR_REQUEST_CANCEL_ALREADY_REQUEST_CANCELED,
            PaymentErrorCode.Credit.ERR_REQUEST_CANCEL_DIFFERENT_FINAL_OPERATION
        };
    }
}
