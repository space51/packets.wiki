# Packets

2.850時点

## Client

| ID  | Name | desc |
| --- | ---- | ---- |
| [C00](C00) | CVersionPacket | バージョン確認 |
| [C02](C02) | CNewUserPacket | 新規登録 |
| [C03](C03) | CLoginPacket | ログイン要求 |
| [C04](C04) | CNewUserInfoPacket | 新規ユーザ追加情報 |
| [C05] | CBackPackPacket | 鞄関連 |
| [C06] | CManufacturePacket | 製造関連 |
| [C07] | CGetPacket | アイテム拾う |
| [C08] | CDropPacket | アイテム捨てる |
| [C09] | CDropGoldPacket | お金捨てる |
| [C0A] | CUserTitlePacket | 称号変更 |
| [C0B] | CQuitPacket | ログアウト |
| [C0C] | CPutRequestPacket | オブジェクト配置要求 |
| [C0E] | CSayPacket | 発言 |
| [C0F] | CMetaDataPacket | temp関連 |
| [C10] | CTransferServerPacket | サーバ転送 |
| [C11] | CChangeDirPacket | 方向変更 |
| [C12] | CMemberListPacket | コミュニティ関連 |
| [C13] | CAttackPacket | スペースキーアタック |
| [C14] | CMinimap | ミニマップ？ |
| [C15] | CCancelNewUserPacket | キャラクター作成キャンセル？ |
| [C16] | CGuidePacket | |
| [C17] | CTradePacket | 露店 |
| [C18] | CWhoPacket | |
| [C19] | CWhisperPacket | ささやき |
| [C1B] | CToggleStatusPacket | 設定変更 |
| [C1C] | CUsePacket | アイテム使用 |
| [C1D] | CEmotionPacket | エモーション使用 |
| [C1E] | CWearPacket | アイテム装備？ |
| [C1F] | CTakeOffPacket | 装備解除 |
| [C25] | CBillingInfoPacket | 課金情報 日本では未使用 |
| [C26] | CChangePasswordPacket | パスワード変更要求 |
| [C27] | CMyGuardianPacket | |
| [C29] | CGivePacket | アイテム譲渡 |
| [C2A] | CGiveGoldPacket | お金譲渡 |
| [C2D] | CItemShopPacket | 課金ショップURL要求 |
| [C2E] | CGroupPacket | グループ関連 |
| [C2F] | CEventAlertPacket | イベント通知 |
| [C30] | CChangeSlotPacket | スロット変更 |
| [C31] | CGuardianPacket | |
| [C33] | CMovePacket | 移動 |
| [C35] | CMapCRCPacket | マップCRC送信 |
| [C36] | CFedexPacket | |
| [C37] | CResetActionPacket | |
| [C38] | CRefreshPacket | 画面リフレッシュ要求 |
| [C39] | CMerchantPacket | |
| [C3A] | CUpdatePartPacket | 装備情報更新要求 |
| [C3B] | CPointWindowPacket | ポイントウインドウ表示要求 |
| [C3C] | CBattlePacket | バトル関連 |
| [C3F] | CFieldMapPacket | |
| [C42] | CExceptionPacket | 例外？ |
| [C43] | CObjectInfoRequestPacket | オブジェクト詳細情報要求（ギルド名や交換可否etc.） |
| [C44] | CShowObjectInfoPacket | オブジェクト情報表示（クリック時・左上窓） |
| [C45] | CReplyCRCPacket | 生存確認応答 |
| [C46] | CTicketPacket | |
| [C47] | CAddAbilityPacket | レベルアップポイント使用 |
| [C48] | CRequestEPPacket | |
| [C4A] | CExchangePacket | 交換 |
| [C4B] | CStipulationPacket | 規約関連 |
| [C4D] | CStartCastSpellPacket | スペル詠唱開始 |
| [C4E] | CRenamePacket | 名前変更？|
| [C4F] | CPortraitPacket | |
| [C53] | CActionSkillUpPacket | |
| [C54] | CMovePathPacket | 移動経路送信 |
| [C56] | CCastSpellPacket | |
| [C57] | CMultiServerPacket | サーバー選択 |
| [C65] | CUseActionPacket | スキル・スペル使用要求 |
| [C68] | CBrowserPacket | ブラウザ使用要求（NexonID認証etc.）|
| [C69] | CColorPalette | |
| [C6B] | CRaidPacket | |
| [C6C] | CScriptPacket | スクリプト関連 |
| [C6D] | CPuzzlePacket | パズル関連 |
| [C6E] | CWantedPacket | |
| [C71] | CProtectorPacket | 守護関連 |
| [C72] | CWebBoardPacket | F2URL要求 |
| [C73] | CDeletequest | |
| [C75] | CCheckTimePacket | 時間計測結果送信 |
| [C76] | CTimerAck | |
| [C77] | CMinigame | |
| [C78] | CEmployeePacket | |
| [C79] | CPetPacket | ペット関連 |
| [C7A] | CProphetWeaponPacket | 預言者変身 |
| [C7B] | CUnionPacket | ユニオン関連 |
| [C7C] | CBulletinBoardPacket | |

## Server


| ID  | Name | desc |
| --- | ---- | ---- |
| [S00](S00) | SVersionCheckPacket | |                           
| [S02](S02) | SCheckPacket | |                                  
| [S03](S03) | STransferServerPacket | |                         
| [S04](S04) | SUserPositionPacket | |                           
| [S05](S05) | SUserAppearancePacket | |                         
| [S06](S06) | SMoveHumanAckPacket | |                           
| [S07] | SDrawObjectsPacket | |                            
| [S08] | SStatusPacket | |                                 
| [S0A] | SMessagePacket | |                                
| [S0B] | SMovePacket | |                                   
| [S0C] | SMoveObjectPacket | |                             
| [S0D] | SSayPacket | |                                    
| [S0E] | SRemoveObjectsPacket | |                          
| [S0F] | SAddInventoryPacket | |                           
| [S10] | SRemoveInventoryPacket | |                        
| [S11] | SChangeDirectionPacket | |                        
| [S12] | SUseActionEndPacket | |                           
| [S13] | SDamageEffectPacket | |                           
| [S14] | SMapCRCPacket | |                                 
| [S15] | SMapSizePacket | |                                
| [S18] | SMetaDataPacket | |                               
| [S19] | SPlaySoundPacket | |                              
| [S1A] | SMotionPacket | |                                 
| [S1C] | SMiniMapPacket | |                                
| [S1E] | SDashPacket | |                                   
| [S1F] | SChangeWeatherPacket | |                          
| [S20] | SChangeHourPacket | |                             
| [S21] | SItemShopPacket | |                               
| [S23] | SEventAlertPacket | |                             
| [S24] | SFedexPacket | |                                  
| [S25] | SResetActionPacket | |                            
| [S27] | SBlinkButtonPacket | |                            
| [S29] | SEffectPacket | |                                 
| [S2A] | SMapEffectPacket | |                              
| [S2C] | SAddLastingSpellPacket | |                        
| [S2D] | SRemoveLastingSpellPacket | |                     
| [S2E] | SFieldMapPacket | |                               
| [S2F] | SMerchantPacket | |                               
| [S31] | SGuardianPacket | |                               
| [S32] | SRequestEPPacket | |                              
| [S33] | SPutHumanObjectPacket | |                         
| [S34] | SObjectInfoReplyPacket | |                        
| [S36] | SUserListPacket | |                               
| [S37] | SAddEquipmentPacket | |                           
| [S38] | SRemoveEquipmentPacket | |                        
| [S39] | SSelfLookPacket | |                               
| [S3A] | SUpdateGroupMembersPacket | |                     
| [S3B] | SRequestCRCPacket | |                             
| [S3C] | SShowObjectInfoPacket | |                         
| [S3D] | SBattlePacket | |                                 
| [S42] | SExchangePacket | |                               
| [S43] | SColorPalettePacket | |                           
| [S44] | SScriptPacket | |                                 
| [S46] | STicketPacket | |                                 
| [S48] | SCancelCastSpellPacket | |                        
| [S49] | SPortraitPacket | |                               
| [S4A] | SBadGuyPacket | |                                 
| [S4B] | SBouncePacket | |                                 
| [S4E] | SRenamePacket | |                                 
| [S51] | SBlockClientPacket | |
| [S52] | SCastSpellPacket | |
| [S56] | SMultiServerPacket | |
| [S58] | SMapStatusPacket | |
| [S5D] | SRaidPacket | |
| [S5F] | SDieObjectsPacket | |
| [S60] | SStipulationPacket | |
| [S61] | SWebBoardPacket | |
| [S62] | SAddActionPacket | |
| [S63] | SRemoveActionPacket | |
| [S64] | SMovePathPacket | |
| [S66] | SCheckTimePacket | |
| [S67] | SManufacturePacket | |
| [S68] | SBrowserPacket | |
| [S6A] | SBackPackPacket | |
| [S6C] | SMemberListPacket | |
| [S6E] | STradePacket | |
| [S71] | SProtectorPacket | |
| [S72] | SMinigame | |
| [S73] | SExpandedInventoryPacket | |
| [S74] | SEmployeePacket | |
| [S75] | SMultiMotionPacket | |
| [S76] | STimerPacket | |
| [S77] | SPetPacket | |
| [S78] | SBulletinBoardPacket | |
| [S79] | SWantedPacket | |
| [S7B] | SUnionPacket | |
| [S7C] | SPuzzlePacket | |
| [S7E] | ハンドラなし | 接続応答 |