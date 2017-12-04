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
