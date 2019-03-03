http://gungnir-odin.hatenablog.com/entry/20121218/1355841250
https://t-shukujo.com/send_list_type_with_ajax/
TODO form load 	onblur javascrit checkevent bind
func_EventOnBlurNumber

func_DoLoadProcess

月間線量入力を不可 可設定　focus	
            	/**
            	 * 水晶体５年間実績小計
            	 * 当年度の場合、年間計画線量の累加、その以外の場合、年度実績小計
            	 */
            	senryoNenShokei = SenryoUtil.numericCalculater(senryoNenShokei, form.nowNendoIdx.intValue()!=idx?senryo:senryoTsukiShokei, SenryoUtil.CALC_PLUS);
            	/**
            	 * 水晶体５年間合計
            	 * 年間計画線量の累加
            	 */
            	senryoNenGokei = SenryoUtil.numericCalculater(senryoNenGokei, senryo, SenryoUtil.CALC_PLUS);

            	// 当年度以降の場合
            	if(form.nowNendoIdx.intValue()<=idx){
            		// 水晶体計画線量
            		FieldUtils.writeField(form, "nenkanSenryo" + String.valueOf(idx), getStrSenryoData(senryo));
            	}else{
            		// 水晶体実績線量
            		FieldUtils.writeField(form, "nenJikkoSenryo" + String.valueOf(idx), getStrSenryoData(senryo));
            	}
            }

            // 当年度の実績線量は年度実績小計を設定
            FieldUtils.writeField(form, "nenJikkoSenryo" + String.valueOf(form.nowNendoIdx.intValue()), getStrSenryoData(senryoTsukiShokei));
            // 表示用の水晶体５年間実績小計
        	form.nenJikkoSenryoShokei = senryoNenShokei==null?null:String.valueOf(df1.format(senryoNenShokei.doubleValue()));
        	// 表示用の水晶体５年間合計
        	form.nenkanSenryoGokei = senryoNenGokei==null?null:String.valueOf(df1.format(senryoNenGokei.doubleValue()));