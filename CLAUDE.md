# 遊ぶところ撮影ツール（index.html）

YouTube企画の撮影用WebRTCビデオ通話アプリ。単一HTMLファイル、Firebase RTDBでシグナリング（メッシュ接続、最大10人。2026-11-28にUC指示で6→10）。
修正指示は `AI人狼_通話ツール_修正指示メモ.md` を参照。

## 画面の構成（2026-10-09 UC要望で組み直し）

機能を足すたびに縦に積んでいてわかりにくかったため、配信・収録ツール（StreamYard・OBS・Riverside）の形を参考に組み直した。UCとUI案（claude.aiのDesignキャンバス「撮影ツール UI案」）で形を決めてから実装。
- **上のバー（`#topBar`）**：今の状態だけ。ルームと人数（`#roomChip`）、録画中のチップ（`#recIndicator`）、全画面・別ウィンドウのボタン。その下にレイアウト同期の通知（`#layoutSyncPanel`。許可/拒否ボタンがあるので帯のまま）。レイアウト同期は毎回使うので帯・申請ボタン（`#layoutSyncBtn`、横いっぱい）は鮮やかな緑、リーダー中の「同期を終了」は赤（UC要望 2026-11-29、dailiesで緑を選択）。
- **真ん中（`#stageArea`）**：配置エリア。16:9のまま画面の高さに収まる幅にする（`width: min(100%, calc((100vh - 上 - 下 - 余白) * 16/9))`）。`#callScreen`は`display:flex`の縦並び・高さ100vh（入室時に`callScreen.style.display = "flex"`）。
- **右のパネル（`#sidePanel`）**：タブ「参加者／早押し／サイコロ／配置／背景・枠／録画」（`.sideTab[data-tab]`→`.sidePane[data-pane]`、`showSideTab`、最後のタブはlocalStorage `sideTab`）。
  - 参加者：1人＝1枚のカード（`.pRow`、ドラッグで並び替えは従来どおり`swapOrder`）。マイク・カメラ・聞こえる音量だけ出し、枠ON/OFF・重なり順・ズーム・反転・共有の終了は「…」（`.pMore`、開いているものは`openMoreKeys`で再描画後も開いたまま）。
  - 早押し：ルール設定とイントロクイズは`<details class="fold">`で普段は閉じる（`#introRow`はdetails自体）。スコアボードのボタンもここ。
  - 配置：テンプレート・レイアウト同期・マス目・「配置エリアに出すもの」（名前・演出・バッジのON/OFF）。背景・枠：背景と共通の枠・自分の枠をプレビュー付きで（`updateBgPreview`/`updateFramePreviews`、`applyBgImage`/`applyFrameImageToAllTiles`から更新）。録画：録るもの・システム音声・保存したファイル・結果をコピー。
- **下のバー（`#controlBar`）**：自分の操作。マイク（音量メーター付き、`barMicMeter`）、ノイズ抑制（押すと「音声の設定」の小窓。中にノイズ抑制のON/OFF・強さ・メーター・EQ。表示は`updateAudioSettingsBtn`、無音警告が出たら赤くなる）、カメラ、画面共有（▴で画質・画面の音の小窓）、全体ミュート、右端に「録るもの」のチェック（`#barRecTargets`の中に`recTargetGrid/Self/Screen`）と録画開始/停止（`#recBtn`）。下のバーのマイク・カメラは`toggleMicFor(myId)`/`toggleCamFor(myId)`、表示は`updateControlBar`（`renderControls`の最後）。
- 早押しボタン（`#buzzBtn`）は早押しタブの上の方（UC指示 2026-10-09で下のバーから戻した）。サイコロの「振る」はサイコロタブだけ。
- **同じチェックを複数のタブに置く**（UC指示 2026-10-09）：「配置エリアに出すもの」のうち早押しの演出・○×をカメラには早押しタブにも、サイコロの演出・出目をカメラにはサイコロタブにも置く。処理は配置タブの元のチェック（id付き）が持ち、写しは`<input class="mirrorOf" data-of="元のid">`。写しを変えると元を変えて`change`を出し、元が変わると`syncMirrorsOf`で写しを合わせる。
- 名前表示は廃止（UC指示 2026-10-09）。タイルの`.nameLabel`は他の処理が名前を書き込むので要素は残し、CSSで常に非表示（録画にはもともと描いていない）。
- **入室後のマイク・カメラの切り替え**（UC要望、2026-10-09）：下のバーのマイク・カメラの「▴」で「使うマイク／使うカメラ」の小窓（`#micPopover`/`#camPopover`、開くたびに一覧を取り直す）。選ぶと`switchMicDevice`/`switchCamDevice`：新しい機器を先に`getUserMedia`で取り（取れなければ今のまま・理由を表示）、`localStream`の古いトラックと入れ替えて`stop()`、ON/OFF（enabled）は引き継ぐ。マイクは`setupNoiseGate`を作り直して`audioSender.replaceTrack`、カメラは`setupCameraZoom`を作り直して自分のタイルと`videoSender.replaceTrack`（＋`applyCameraSenderParams`）。再交渉なし。選んだ機器は入室画面と同じキー（`aiJinroMicDeviceId`/`aiJinroCamDeviceId`）に保存。取得条件は入室と共通の`micConstraints`/`camConstraints`。自分のカメラ／PC画面の個人録画中は、録画中のトラックが止まるので切り替えない（マイクはself・screen、カメラはselfの録画中）。
- 小窓を開くボタンは`.popToggle`（`data-pop`＝小窓のid、`data-onopen`のイベントを開いたときに出す）。押したボタンの上に出す。
- 小窓（`.popover`）は外側クリック・Escで閉じる。画面の音が取れなかった注意（`showScreenAudioNote`）は画面共有の小窓を開いて見せる。
- 要素のidは組み直し前と同じにしてあるので、各機能の処理はそのまま動く（`videoGridBar`・`displayOptionsBar`だけ廃止）。

## RTDB構造

```
rooms/{ROOM_ID}/members/{peerId}: { name, joinedAt, sharing, screens, cameraOn, buzzSpectator, buzzTeam }
rooms/{ROOM_ID}/signals/{toId}/{fromId}/{pushId}: { type: "offer"|"answer"|"candidate", payload }
rooms/{ROOM_ID}/status/{fromId}/{toId}: { state, updatedAt }
rooms/{ROOM_ID}/layoutSync/leaderId: peerId              // レイアウト同期の現在のリーダー（先着優先、runTransactionで排他制御）
rooms/{ROOM_ID}/layoutSync/followers/{peerId}: "accepted" | "rejected"
rooms/{ROOM_ID}/layoutBg/{leaderId}: { dataUrl|null, updatedAt }   // リーダーの背景画像（JPEG・最大1920×1080に縮小）
rooms/{ROOM_ID}/layouts/{leaderId}: { tiles: { [peerIdまたは`${peerId}-screen`]: {left,top,width,z}(0〜1の相対値) }, updatedAt }
rooms/{ROOM_ID}/memberFrames/{peerId}: { dataUrl, updatedAt }   // 各自の「自分の枠」（PNG・最大1920×1080）
rooms/{ROOM_ID}/scoreboard: { on }   // （廃止 2026-10-22。読まない）
rooms/{ROOM_ID}/dice/config: { enabled }   // サイコロ機能を使うか（誰でもON/OFF可）
rooms/{ROOM_ID}/dice/log/{pushId}: { name, n, m, values: [...], total, at }
rooms/{ROOM_ID}/buzzer/host: { name, at }
rooms/{ROOM_ID}/buzzer/music: { playing }   // イントロクイズの曲が流れているか（曲名は送らない）
rooms/{ROOM_ID}/buzzer/config: { enabled, ptsCorrect, ptsWrong, answerSec, winPts, maxWrong, teamMode }
rooms/{ROOM_ID}/buzzer/state: { question, phase, status: "open"|"answering"|"done", answererId, answerDeadline, lockedOut: {entityKey: true}, judge: {id, correct, name} }
rooms/{ROOM_ID}/buzzer/presses/{phase}/{peerId}: { at, recv, name, team }
rooms/{ROOM_ID}/buzzer/scores/{nameKey}: { name, team, points, correct, wrong }
rooms/{ROOM_ID}/buzzer/log/{pushId}: { question, name, correct, order: [{name, diffMs}] }
rooms/{ROOM_ID}/whiteboard/{画面共有タイルのキー}/{pushId}: { by, c, w, p }   // 画面共有への書き込みの線（pは"x y x y …"、0〜10000の整数）
```

## 切断からの自動復帰（UC報告 2026-10-15「通話から外れる。自分以外の画面が固まって声が聞こえなくなる」）
- 原因：回線が一瞬切れるとFirebaseのサーバーが`onDisconnect`で`members/{自分}`を消し、相手は自分との接続を閉じる。以前は入り直す処理も、WebRTCが切れたときにつなぎ直す処理も無く、本人の画面は相手の映像が止まったままになっていた。
- **自分の再登録**（`rejoinRoom`）：`listenMembers`で自分の`members`が無い（または名前・joinedAtが無い＝`update()`だけが書かれた残骸、`isMyMemberValid`）のを見たら、自分の接続を全部閉じ（タイルは残す）、最後に見た自分の内容（`myMemberCache`）に**前と同じjoinedAt**（ホスト判定・接続の向きを変えない）と新しい`conn`を付けて`set`し直す。`.info/connected`の監視（`listenDbConnection`）で、つながり直したら`onDisconnect`を掛け直し（サーバーで一度実行されると消える。`armMyDisconnectCleanup`）・`publishMyFrame`。切れている間は画面上部に赤い案内（`#reconnectNotice`）。
- **相手側**：`members/{id}/conn`（接続の世代）が`peers[id].conn`と変わったら、その人との接続を閉じて作り直す。後から入室した側がofferを出す既存のルールのまま。
- **WebRTCだけ切れたとき**（Firebaseはつながったまま。`watchPeerHealth`、`onconnectionstatechange`から）：offerを出す側（`isInitiator`＝後から入室した側）だけが動く。disconnected/failedが4秒続いたら`restartIce()`、20秒戻らなければ`reset`シグナルを送って接続ごと作り直す（`rebuildPeerConnection`。受け側は`reset`で接続を閉じ、続くofferで新しく作る。相手ごとのシグナルは順番に処理されるので順序は保たれる）。
- 録画は自分のタブの中で続く（接続を作り直すと`ontrack`で映像・音声がタイルと合成録画に付き直す）。
- テスト：mockdb.jsに`.info/connected`と`__mockDrop()`（未接続にしてonDisconnectを実行）／`__mockReconnect()`を足し、テスト用コピーだけで`window.__t = { peers, rebuildPeerConnection, members }`を出して2タブで確認（どちらが落ちても映像が動き出し音声トラックがlive、録画は1本で続く）。
- 未対応：レイアウト同期のリーダーが落ちると同期は解除される（各自の配置は直前のまま残る）。TURNサーバーは無い（STUNのみ）。

## 声のルーム（ブレイクアウト。UC要望 2026-10-17「画面は共有したまま、AルームBルームみたいに音声だけ分けたい」）
- 参加者タブの「🔈 声のルーム」で**各自が**ルームを選ぶ（全体／A〜D、`VOICE_ROOMS`）。`members/{id}/voiceRoom`（""＝全体）。入室時は全体。映像・画面共有・配置・早押しは今までどおり全員で共有。
- 声は**送る側で**切り分ける：相手ごとの`entry.audioSender`を`replaceTrack`で、同じルームならマイク（`micTrackToSend()`）、違うルームならイントロクイズの曲だけのトラック（`getIntroOnlyTrack()`＝`introBus`→専用のdestination。曲が無ければ無音）に差し替える（`applyVoiceRouting`、つなぎ直しなし）。受け取り側で消す方式ではないので、レイアウト録画の音声は自然に「その人に聞こえている声」になる（UCの選択）。
- 判定は`sendsVoiceTo(peerId)`：同じルーム／相手がホストで「👂 全部のルームを聞く」ON（`members/{hostId}/hearAll`、既定ON・`!== false`で判定。UC要望 2026-10-17でON/OFFできるように。OFFだとホストも自分のルームの声だけ）／自分がホストで「📢 全体に話す」ON（`members/{hostId}/voiceAll`、ホストにだけスイッチを表示）。ホストは`roomHostId()`（`isRoomHost()`と同じ決め方）。
- 早押しの効果音は各端末で鳴らしているので影響なし。イントロクイズの曲は違うルームの人にも曲だけのトラックで届く（UCの選択「全員に流す」）。画面共有の音は別のsenderなので全員に届く。
- 振り分け直しのきっかけ：membersの変化（`listenMembers`の最後）・`buzzer/host`の変化・マイクの切り替え・ノイズ抑制の作り直し（以前は各所で`audioSender.replaceTrack(outgoingAudioTrack)`していたのを`applyVoiceRouting()`に一本化）。新しい接続は`createPeerConnection`で最初から`audioTrackFor(peerId)`を`addTrack`する。
- 誰かがルームに分かれている間だけ上のバーに`#voiceRoomChip`（「🔈 声: Aルーム」、ホストが全体に話し中ならその旨）。
- テスト（2026-10-17）：mockdbのテスト用コピーで3タブ（A=ホスト・B・C）。送信トラック（mic/intro）と受信側の`totalAudioEnergy`の増え方で、全体→BだけAルーム→ホストが全体に話す→ホストが曲（オシレーターを`introBus`へ）→B・CがAルーム→全員全体、の各段階で想定どおり聞こえる／無音になることを確認。偽マイクのビープはRNNoiseで消えるので、テストではノイズ抑制をOFFにする。

## 画面共有（カメラと別タイル表示）

- カメラ映像と画面共有映像は別々の `RTCRtpSender`（`addTrack`/`removeTrack`）で送信する。`replaceTrack`は使わない。
- 通話中のトラック追加・削除は再交渉(renegotiation)を伴うため、`onnegotiationneeded` + Perfect Negotiation パターンで衝突を解決する（`peers[id].polite`/`makingOffer`/`ignoreOffer`）。polite側は「後から接続してきた側（`isInitiator=false`）」に固定。
- **シグナルは相手ごとに届いた順で1つずつ処理する**（`signalChains[fromId]`のPromiseの鎖、2026-09-29修正）。以前は`handleSignal`を待たずに並行処理しており、共有中に途中入室した人に「answer」と「画面共有を足すoffer」が続けて（Firebaseの1回の更新で）届くと、answerの`setRemoteDescription`中にofferが衝突扱い（impolite側なので無視）で捨てられた。共有側は`have-local-offer`のまま止まり（接続状態はconnectedのまま）、その人にだけ共有画面が届かなかった（「しのだけ毎回見えない」の原因）。モックに受信のまとめ届け（`?lat=`）を入れて再現・修正を確認済み。
- 保険として、再交渉のofferに10秒返事が無いときは同じofferを送り直す（`updateStats`内、`entry.offerSentAt`）。相手が旧バージョンでofferを捨てた場合もこれで回復する（約10〜15秒後に共有画面が届く）。
- ストリーム種別（camera/screen）の判別は、**RTDBの別ノードではなく、offer/answerのシグナルpayloadに`streamKinds: { [MediaStream.id]: "camera"|"screen" }`を同梱**して伝える方式にしている（mid はPCペアごとに採番されるため、共有ノードで持つと整合性が壊れるのを避けるため）。受信側は`entry.remoteStreamKinds`にマージして保持し、`pc.ontrack`の`e.streams[0].id`で参照する。
- **画面共有の画質**：ヘッダーの選択（`SCREEN_QUALITY_PRESETS`、localStorage `screenQuality`）で、文字くっきり（contentHint=detail・15fps・2.5Mbps・maintain-resolution）／動き優先（motion・30fps・4Mbps・maintain-framerate）／高画質（detail・30fps・6Mbps）。共有中に変えても`applyScreenQualityToTrack`と`applyScreenSenderParams`で即反映。メッシュなので送信量は「ビットレート×相手の人数」。
- 送信側の`maxBitrate`等は接続確立前だと`encodings`が空で設定できないため、`updateStats`（2秒ごと）で毎回かけ直す（値が同じなら何もしない）。
- **1人で複数の画面を共有できる（最大`MAX_SCREENS_PER_PERSON`=4、2026-09-27〜）**。「🖥 画面共有」ボタンを押すたびに1画面追加（`addScreenShare`）。各共有に空いている最小の番号nを振り（`myScreens`: n→MediaStream）、相手ごとの送信は`entry.screenSenders[n]`。個別の終了は操作パネルの自分の画面共有行の「■ 終了」かブラウザの「共有を停止」（`stopScreenShare(n)`）。
- 画面番号は`members/{id}/screens`（`{ s1: true, s3: true }`。数字キーだとRTDBが配列にするので`s`付き）に書き、`sharing`は「1つ以上共有中か」として旧バージョン互換で残す（`publishMyScreens`）。`screens`が無い（旧バージョンの）相手は`sharing`だけで画面1つとみなす（`memberScreenNums`）。offer/answerに`streamKinds`と並べて`screenNums: { [MediaStream.id]: n }`も同梱し、受信側は`entry.remoteScreenNums`で番号を引く（無ければ1）。
- **画面の音も共有できる**（UC要望、2026-10-04）：ヘッダーの「画面の音も共有」（localStorage `screenShareAudio`）がONなら、`getDisplayMedia`に`audio`（エコー除去・ノイズ抑制・自動音量はOFF、`restrictOwnAudio: true`で画面全体の音からこのページ自身の音＝相手の声を除く（対応ブラウザのみ））と`systemAudio: "include"`を付ける。設定は共有を始めるときに読むので、共有中に変えても次の共有から。ウィンドウ共有などで音が取れなかったときはチェックボックスの横に注意を10秒出す（`showScreenAudioNote`）。
  - 音声トラックは画面の映像と**同じMediaStream**で`addTrack`し（`entry.screenAudioSenders[n]`、128kbps `SCREEN_AUDIO_BITRATE`）、相手はそのストリームを画面共有タイルの`<video>`でそのまま鳴らす。`ontrack`はトラックごとに来るので、audioのときに`connectAudioSource(screenKey)`（レイアウト録画の全員の音声へ）と操作パネルの再描画を行う。
  - 自分の画面共有タイルの`<video>`は常にミュート（自分のPCで既に鳴っているため）。別ウィンドウ表示の`syncPopAudio`・`popInGrid`も自分の画面は鳴らさない。自分の画面の音はレイアウト録画には入れる。
  - 操作パネルの画面共有行：相手の音ありの画面は「🔊 ミュート」（この端末だけ、`locallyMutedPeers`に画面のキー）と「聞こえる音量」（`peerVolumes`のキーは「名前（画面共有n）」、`volumeNameOf`）。自分の画面は「🔊 音あり」表示。全体ミュートは画面の音にも効く。
- **画面共有タイルは共有元の縦横比で表示する**（UC要望、2026-09-28。16:9以外のウィンドウや縦長の画面も映すため）：`.tile.screenTile`の`<video>`に、`loadedmetadata`/`resize`イベントで`videoWidth/videoHeight`の`aspect-ratio`をインラインで設定する（`applyScreenAspect`、比率は`tile.dataset.aspect`。1%未満の揺れは無視）。配置データは従来どおりleft/top/widthだけで、高さは各端末が映像の比率から決める（レイアウト同期・テンプレートの形式は変更なし）。配置エリアの下にはみ出すときは上へずらし、それでも入らない縦長は幅を縮める（`fitTileInGrid`、追従中は何もしない）。リサイズハンドルも下にはみ出さない幅までに制限。合成録画はタイルの矩形に映像を描くのでそのまま同じ比率になる。カメラ・スコアボードは16:9のまま。
- 画面共有の開始・終了は自分の`members/{myId}/sharing`/`screens`に反映し、受信側はこのフラグを正として画面共有タイルの表示/削除を同期する（`removeTrack`後の相手側track状態イベントには依存しない）。
- タイルのDOM要素キーは、カメラ＝`peerId`、画面共有＝1つ目`` `${peerId}-screen` ``・2つ目以降`` `${peerId}-screen${n}` ``（`screenKey`。1つ目は旧キーのままなので保存済みの配置が効く）で区別する（`computeSlots()`が返すスロットに`kind: "camera"|"screen"`と`key`を持つ）。

## 画面共有への書き込み（ホワイトボード。UC要望 2026-11-17「画面共有の一部に参加者全員がかけるホワイトボード」）
UCがdailiesで「画面共有の映像の上に全員で直接書き込む（透明な板）」を選択（範囲を決める案・独立したタイルの案は選ばず）。
- 下のバーの「✏ 書き込み」で書き込みモード（`setWbPen`）。配置エリアの下（`.stageHint`の代わり）に`#wbToolbar`：色6色・太さ（細/中/太、localStorage `wbColor`/`wbWidth`）・消しゴム（なぞった線を丸ごと消す、誰の線でも）・1つ戻す（自分の線、Ctrl+Z）・自分の分を消す・全部消す（3秒以内の2回押し）・終わる（Esc）。
- 画面共有タイルごとに`<canvas class="wbCanvas">`（`wbAttachToTile`、`createVideoTile`から）。書き込みモード中だけ`pointer-events`が効き、pointerdownで`stopPropagation`してタイルのドラッグ・選択を始めない。カメラタイルはモード中も今までどおり動かせる。
- 線は**映像の中身（object-fit: contain）に対する0〜1**で持つ（`wbContentRect`）。タイルの大きさ・トリミング・縦横比・別ウィンドウが端末ごとに違っても同じ場所に出る。canvasはvideoの位置・大きさに200msごとに合わせる（`wbSyncCanvas`、変わったときだけ描き直し）。
- 同期：`whiteboard/{タイルのキー}/{pushId}`。書いている途中も80msごとに同じ線を`set`し直すので相手にもリアルタイムに伸びて見える。購読は`onValue`で全体（`listenWhiteboard`）、書いている途中の自分の線は手元を優先（`wbDrawing`）。
- 片付け：共有を始める・やめるときに共有した本人がその画面の書き込みを消す。入室時に、今いない人の画面への書き込みを消す（`pruneWhiteboard`）。
- 録画：レイアウト全体の合成録画で、画面共有タイルの映像を描いた直後に同じ範囲へ線を描く（`drawWhiteboardOnCanvas`、トリミング中はclipの中）。
- テスト（2026-11-17）：mockdbのテスト用コピーをpuppeteerで2タブ。4:3の偽の画面共有に、相手側と共有者側の両方から書いて、反対側の板の同じ位置のピクセルの色・録画フレーム・1つ戻す・消しゴム・全部消す（2回押し）・Esc・共有停止でデータが消えることを確認。

## ホワイトボード（UC要望 2026-12-16「画面共有への書き込みに加えて、ホワイトボードを出せるように」）
- 下のバーの「🗒 ホワイトボード」で**誰でも**出す・閉じる（`rooms/{ROOM_ID}/boardOn: true|null`、`setBoard`/`listenBoard`）。白いcanvas（1280×720）の`captureStream()`を映像タイル`tile-board`（`.boardTile`、スロットの安定キー`BOARD_KEY="board"`、MAX_PEERS以降、既定位置`boardDefaultPos`）として出す。タイマーと同じ仕組みなので移動・サイズ・重なり順・トリミング・合成録画に乗る。
- 書き込みは画面共有と同じ板（`wbAttachToTile`、「✏ 書き込み」のペン・色・消しゴム・戻す・全部消すがそのまま使える）。線は`whiteboard/board/{pushId}`、録画は`drawWhiteboardOnCanvas`。入室時の掃除（`pruneWhiteboard`）はboardを消さない。閉じた人が線を消す（次は白紙）。参加者タブの行にも「✕ 閉じる」。
- テスト（2026-12-16）：テスト環境で2タブ。出す→両方にタイル、Bが書く→A側にも同じ線、閉じる→両方で消えるのを確認。

## レイアウト同期（申請・許可制）

- リーダーは`runTransaction`で`layoutSync/leaderId`を排他的に確保する（先着優先。既に誰かがいる間はボタンを無効化）。切断時は`onDisconnect().remove()`で自動的にリーダー権を手放す。
- 各参加者は個別に`layoutSync/followers/{peerId}`へ"accepted"/"rejected"を書き込む。許可した人だけがリーダーの`layouts/{leaderId}`を購読して追従する。
- タイルの識別は表示スロットではなく`peerId`または`screenKey(peerId, n)`（画面共有タイルも同期対象）。座標は0〜1の相対値。ドラッグ・リサイズ中はリーダー側で100ms間隔にスロットルして`layouts/{leaderId}`へ書き込む（`scheduleLayoutPublish`）。
- 追従中（`followingLayout`が非nullかつ自分がリーダーでない）はこの端末のドラッグ・リサイズ・非表示操作をロックする（`layoutInteractionLocked()`）。
- **背景画像も同期**：リーダーは同期開始時と背景の変更・削除時に、自分の背景を最大1920×1080のJPEGに縮めて`layoutBg/{leaderId}`へ書く（`publishLeaderBg`。位置の同期ノードとは分けて、大きな画像を毎回送らない）。追従中の端末は`followingBg`としてそれを表示し（リーダーが背景なしなら背景なし）、追従をやめると自分の背景（localStorage）に戻す（`applyBgImage`）。合成録画にも背景画像を描く（cover相当）。
- 追従解除（同期解除ボタン、リーダー消失、リーダーからの拒否状態変化）の際は、直前まで見えていたレイアウトをこの端末のローカル配置（スロット基準）に変換して引き継ぐ（`snapshotLayoutIntoLocal`）。手動解除は`myManualUnfollow`フラグで管理し、「再度追従する」で同じリーダーへ許可を取り直さず復帰できる。

## ハンデ（その人だけ声が遅れて聞こえる）
UC要望 2026-11-28（クイズのハンデ）。UCのdailies選択は「声と曲だけ遅らせる（映像はそのまま）」。
- ホストの早押し操作欄の折りたたみ「🐢 ハンデ」で参加者ごとに秒数（0〜10秒、`HANDICAP_MAX_SEC`）を入れる→`buzzer/config/handicap/{fbKey(名前)}`（0は削除）。一覧は`renderHandicapList`（参加者の名前が変わったときだけ作り直し、入力中の欄は上書きしない）。
- 遅らせるのは**受け取る側**：設定された本人の端末で、相手の音声（声・声に混ざったイントロ曲・画面共有の音）を`applyPeerVolume`のWeb Audio経路（`peerBoosts`、src→DelayNode→gain→limiter→destination、要素はvolume=0）に通す。遅れ0かつ音量100%以下なら従来どおり要素で鳴らす。configが変わるたびに`applyAllPeerVolumes`。
- 映像・効果音（各端末で鳴らす）・合成録画の音（`audioDest`）は遅らせない。早押しがオンの間だけ効く（`myHandicapSec`）。本人の早押しパネルに「🐢 ハンデ中：みんなの声がN秒遅れて聞こえます」、ルール表示に「ハンデ 名前 N秒」。
- 誰かが押した瞬間（データチャネルの先行押下も含む）〜回答中・判定中は遅れを0にして、溜まっていた問題文の続きを捨てる（`handicapCutNow`／`refreshHandicapCut`はrenderBuzzerから呼ぶ）。UC指摘「押した後に問題文がそのまま聞こえちゃう」2026-11-28。読み上げ再開（誤答→続き・次の問題）で遅れを戻すときは、ハンデの秒数＋4秒（`HANDICAP_RESUME_EXTRA_SEC`。最初は3秒固定→「まだ聞こえる」で変更）ゲイン0にしてその間に戻す（`b.muteUntil`、UC要望 2026-11-29：戻したとき問い読みの途中が聞こえないように）。再開ミュートは「押下・回答→再開」の切り替え時だけ（`handicapResuming`）。初めて設定したときはミュートしない（新しい経路は`b.fresh`でDelayNodeの中身が空＝繰り返しが起きない）、秒数を増やしたときは増やした分だけ無音（UC要望 2026-11-29）。
- 本人の画面上部中央に`#handicapBadge`（body直下・fixed、videoGridの外なので録画・配置エリア窓に映らない）。「🐢 みんなの声がN秒遅れて聞こえます」／押下〜回答中は緑「いまは遅れなし」／再開ミュート中は赤「🔇 ミュート中 あと◯秒」（`handicapMuteUntilMs`、250msごと更新）。`updateHandicapBadge`はrefreshHandicapCutとrenderBuzzerから。UC要望 2026-11-29。
- 押された瞬間（自分の押下は`pressBuzzer`の先頭＝`handicapSelfPressPhase`、他人はデータチャネル・Firebaseの押下を受けた直後に`refreshHandicapCut`）は**先にゲイン0→0.02秒後に遅れ0**、`HANDICAP_CUT_MUTE_SEC`=2秒無音にしてから回答をリアルタイムで聞かせる（読む人が止まるまでの読みの続きが聞こえていた。UC指摘 2026-11-29）。
- ホストの「⏸ ハンデを一時解除」（`#buzzHandicapPauseBtn`、誰かにハンデがあるときだけ判定ボタンの下に出る）→`buzzer/config/handicapPaused`=true。一時解除中は`handicapCutNow`が真＝遅れなし（解除の瞬間は無音を挟まない）。次の問題に進んでも解除のまま。「▶ ハンデを再開」は押した瞬間に遅れを戻す（ミュートなし。直前N秒の雑談がもう一度聞こえる。`handicapResuming==="pause"`、`wasPaused`で判定。UC要望 2026-11-29「押したらすぐディレイを戻して」）。一時解除を押した瞬間は、かかり途中のミュート（押下の2秒・読み上げ再開のハンデ＋4秒）とバッジの残り秒数も解く（UC指摘「解除を押してから謎にミュート」）。本人バッジは緑「ハンデ一時解除中」。UC要望 2026-11-29（回答後の雑談用）。
- 確認方法：テスト用コピーで受信srcと遅延後gainにAnalyserNodeをつなぎ、偽マイクのビープ（0.5秒周期なので遅れは0.5の倍数以外で試す）の出だしのずれを測る。ノイズ抑制OFF（ビープがRNNoiseで消える）。

## イントロクイズ（早押しの追加機能）

- ホストの操作欄の「🎵 イントロクイズ」で、この端末の音声ファイルを選んで再生する。曲は**通話の送信音声に混ぜて**全員に流す（`introBus`）。混ぜる位置はノイズ抑制・ゲート・EQの**後段**（`setupNoiseGate`内の`connectIntroBusToSend`）。RNNoise/ゲートを通すと音楽が削られるため。`introBus`はスピーカー（本人のモニター）と`audioDest`（合成録画）にも繋ぐ。ノイズ抑制の初期化に失敗して生マイクにフォールバックした場合は曲が送られない。
- 再生は`<audio>`ではなく、通話で既に動いているAudioContextの`AudioBufferSourceNode`で行う（`decodeAudioData`）。`<audio>.play()`はブラウザの自動再生制限で、クリック直後以外（誤答後の自動再開など）の再生が拒否されることがあるため。一時停止位置は`introOffset`で自前管理。
- **早押しで自動停止**：その問題（phase）で最初の押下が届いた瞬間（`announceBuzzPress`→`introAutoStopOnPress`）に、曲を流している端末で一時停止する。ホスト判定に関係なく「流している端末」で止まるので、途中でホストが交代しても止まる。
- **不正解なら続きから再生**：早押しで自動停止した場合だけ（`introPausedByBuzz`）、×の演出後に再開する。手動の一時停止では再開しない。
- 正解（または「次の問題へ」）で次の曲を頭出し（再生はホストが▶）。「押し直し」では曲はそのまま。
- 曲名は流している端末にだけ表示する。他の人には`buzzer/music/playing`で「♪ 曲が流れています」とだけ出す。

## タイルの選択・整列・ガイドライン（パワポ風）
UC要望（2026-10-15）。ボタンの置き場所（右パネル「配置」タブの先頭）とガイドの種類（全部入り・個別ON/OFF）はUCがdailiesで選択。
- **選択**：タイルをクリックで選択、Ctrl/Shift＋クリックで追加・解除、何もない所（`e.target === videoGrid`）をドラッグで囲んで選択（`#selMarquee`）、空クリックで解除、Ctrl+Aで全部、Escで解除。`selectedTileIds`は選んだ順で、先頭が大きさを揃える基準（2つ以上のときオレンジ枠`.selAnchor`、他は青枠`.selected`）。複数選択中に修飾キーなしで押して動かさず離すとそのタイルだけの選択（パワポと同じ）。追従中（`layoutInteractionLocked`）は選択できない。`renderGrid`の最後の`renderTileSelection`で消えた・隠れたタイルを外す。
- 自分のカメラのShift＋ドラッグ（ズーム中のパン）は**ズーム中だけ**にした（Shift＋クリックを選択に使うため）。
- **まとめて移動**：`makeDraggable`は選択中のタイル全部を同じだけ動かす（全体の外接矩形が配置エリアからはみ出さない範囲。グリッドスナップはつかんだタイルの左上で合わせる）。矢印キーで1px相当（マス目ON時は1マス）、Shift＋矢印で10倍（`onLayoutKey`、別ウィンドウにも登録）。
- **整列**（`runAlignOp`）：左・左右中央・右・上・上下中央・下。2つ以上なら選択範囲の外接矩形、1つだけ／「配置エリアに合わせる」（localStorage `alignToStage`）ONなら配置エリアに対して。**均等**（distH/distV）：両端のタイルを固定して間を等間隔（パワポと同じ）。2つ以下か「配置エリアに合わせる」なら配置エリアの端から端まで（1つなら中央）。**大きさ**：幅を揃える＝基準と同じ幅、高さを揃える＝そのタイルの比率のまま基準と同じ高さになる幅（配置データは幅だけなので）。左上は保ち、はみ出す分だけずらす。最後に各タイル`saveTileRect`（保存＋リーダーなら配信）。
- **来る予定の人の仮タイル**（UC要望 2026-11-28。全員そろう前に配置を準備したい。UCのdailies選択は「前に入った人は自動＋名前を入力して追加」）：`slotByName`に覚えているカメラのスロット（`"c:名前"`、0〜MAX_PEERS-1）で今だれもいない所に、点線の仮タイル`.tile.placeholderTile`（id `tile-ph-{スロット番号}`、映像なし）を出す（`renderPlaceholderTiles`、`renderGrid`から）。位置はそのスロットの`tilePositions`なので、動かしておけばその名前の人が入ったときにそこへ映り、抜けるとまた仮タイルに戻る。配置タブの「来る予定の人」で名前を入れて追加＝`slotByName`に空きスロットを予約（`addPlaceholderName`）、仮タイル右上の×＝その名前の予約を消す（`removePlaceholderName`）。映像が無いので合成録画には描かれない。別ウィンドウ（`.popped`）・追従中は出さない。レイアウト同期にも送らない（slotsに入らないため）。
- **四隅でサイズ変更**（UC要望 2026-11-28。以前は右下だけ）：`.resizeHandle[data-corner=tl|tr|bl|br]`を4つ置き、`makeResizable`はつまんだ角の反対側の角を固定する（左の角は右端固定で`left`も動かす、上の角は下端固定で`top`も動かす。縦横比は映像のままなので持つのは幅だけ）。上の角は上端が0%を超えない幅まで、左の角は左端が0%を超えない幅まで。グリッド吸着は動いている側の縦の辺で合わせる。ハンドルはマウスを乗せたとき・選択中だけ表示（別ウィンドウ`.popped`では出さない）。
- **元に戻す**（Ctrl+Z／ボタン）：整列・ドラッグ（動かし始め）・リサイズ・矢印キー（1秒以内の連打は1回分）の前の`tilePositions`を最大40件（`layoutUndoStack`、向きが違う記録は飛ばす）。
- **ガイドライン**（`applyGuides`、`#guideLayer`のSVG、viewBox 0〜100・`non-scaling-stroke`）：外周の余白線（端から○%、既定5%・ON、`guideMargin`/`guideMarginPct`）、中央の十字線（既定ON、`guideCenter`）、三分割線（既定OFF、`guideThirds`）。**スマートガイド**（既定ON、`smartGuides`）：ドラッグ中、動かしている範囲の左端・中央・右端（上下も）が、他のタイルの端・中央／配置エリアの端・中央／表示中の余白線・三分割線から6px以内なら吸い付き、赤い線（`#smartGuideLayer`）を出す。Alt押しながらで無効。マス目スナップより優先。
- 選択の枠・ガイド線は画面だけ：合成録画はタイルの映像しか描かないので映らない（録画フレームで確認済み）。別ウィンドウ（配信用）では`#videoGrid.popped`で隠す。

## タイルのトリミング（カメラ・画面共有）
UC要望（2026-10-11）。参加者タブの各行の「…」→「✂ トリミング」で、配置エリアのそのタイルが編集モードになる（`startTileCrop`）。
- 編集中はタイルを映像全体の大きさに広げ（切り抜いていた部分は今と同じ位置・大きさのまま）、黄色の点線の枠（ドラッグで移動、四隅と辺の■でサイズ変更）で見せる範囲を選ぶ。「✔ 完了」（Enter）／「全体に戻す」／「やめる」（Esc）。完了すると選んだ範囲がその場所・大きさのままタイルになる。
- **送る映像そのものは切らない**（自分のカメラのズーム`camZoom`とは別物）。表示側でvideoをタイルより大きく置き、タイルの`overflow: hidden`で隠す（`applyTileCrop`、`.tile.cropped`。タイルの`aspect-ratio`を切り抜いた範囲の比率にし、`dataset.cropAspect`はリサイズの下はみ出し制限にも使う）。比率は映像の元の解像度から計算するので、`loadedmetadata`/`resize`でかけ直す。
- 配置の一部としてスロットごとに保存（`tilePositions[idx].crop = {x, y, w, h}`、映像の元の大きさに対する0〜1。`normCrop`でほぼ全体ならnull）。向き（横/縦）ごと・テンプレート・名前固定のスロットにそのまま乗る。レイアウト同期は`layouts/{id}/tiles/{key}/crop`（追従中はトリミングできない）。合成録画はタイルの矩形で`clip`してから映像を描く。
- 編集中は`.cropEditing`で`positionTile`が位置を動かさない。

## 最大人数（`MAX_PEERS = 10`）
- 2026-11-28にUC指示で6→10人。スロット番号はカメラ0〜9・画面共有が10以降。6人時代に保存した画面共有のスロット（6以上）は、起動時に1回だけ`migrateSlotsTo10`で+4する（`slotByName`の"c:"以外、配置・テンプレートの横/縦、localStorage `slotLayoutV`="2"で済み）。
- 既定の配置：横は1〜6人目が従来の3列×2段、7〜10人目は下の帯（top 80%）に幅20%で4つ。縦は1〜6人目が中央3段、7・8人目は下（75.5%）、9・10人目は上（9.5%）。組み込みテンプレートの名前は「初期配置」に変更。
- メッシュなので各自が9人分送受信する（カメラ送信500kbps×9≒4.5Mbps＋音声）。1台のChromeで10タブ（偽カメラ1080p）を動かすとCPU不足で接続が揺れて繋がりきらないので、自動テストは偽カメラを160×90・5fpsに絞る（`evaluateOnNewDocument`で`getUserMedia`を包む）と10人全員つながる。

## タイルのスロットは名前で固定（入り直しで配置が崩れない）
UC要望（2026-10-10）。タイルの位置はスロット番号ごとに保存（`tilePositions[idx]`）しているが、以前はスロットを入室順で詰めて決めていたため、誰かが抜けると後ろの人が詰まり、入り直した人は最後尾のスロット（＝他人の位置）に入っていた。
- 今は`computeSlots`が**名前→スロット番号**をlocalStorage `slotByName`に覚えて割り当てる（`assignStickySlots`）。カメラは`"c:名前"`（0〜MAX_PEERS-1）、画面共有は`"s:名前#番号"`、スコアボードは`"scoreboard"`（MAX_PEERS以降）。
- 抜けた人のスロットは空けたまま（他の人を詰めない）。同じ名前で入り直すと元のスロット＝元の位置に戻る。新しい人は、誰にも覚えられていない空きスロットの先頭に入る（なければ空きの先頭）。同じ名前が2人いるときは先に置いた人だけ覚える。
- 参加者タブでの並べ替え（`swapOrder`）は2人の覚えているスロットを入れ替える。「配置をリセット」で`slotByName`も消える（入室順に並べ直し）。追従解除時の`snapshotLayoutIntoLocal`は今いない人のスロットの位置も残す。

## 配置エリアの向き（横16:9／縦9:16＝ショート動画用）
UC要望（2026-10-10）。「配置」タブの「画面の向き」で切り替える。この端末の設定（localStorage `stageAspect`＝`"landscape"`/`"portrait"`）。
- 縦のときは`#videoGrid`/`#gridPlaceholder`に`.portrait`（aspect-ratio 9/16）。別ウィンドウも縦（540×960で開く・切替時は`resizeTo`）。カメラタイル自体は16:9のまま。
- **配置・テンプレート・背景は向きごとに別保存**：`orientKey(base)`で縦は`aiJinroTilePositionsPctPortrait`／`aiJinroLayoutTemplatesPortrait`／`aiJinroBgImagePortrait`（横は従来のキーのまま）。切替は`switchLocalStageAspect`（配置・テンプレートを読み込み直す）。縦の既定配置は2列×3段で中央（`defaultPos`）、既定テンプレートは`BUILTIN_TEMPLATES_PORTRAIT`。
- 表示する向きは`effectiveStageAspect()`（追従中はリーダーの`layouts/{id}/aspect`）。`renderGrid`の最初の`applyStageAspect()`で反映（変わったときだけ背景・マス目を引き直す）。追従を抜けたときは見ていた向きにこの端末も切り替えてから配置を引き継ぐ。リーダーは向きを変えたら配置と背景を配り直す。
- レイアウト全体の録画は縦なら**1080×1920**（ファイル名は`日付_all_縦_時刻.mp4`）。録画中は向きを変えられない。
- 立体ダイスは縦でも収まるよう列数を配置エリアの縦横比から決める。

## 配置エリアの別ウィンドウ表示（配信用）

- 「🗗 配置エリアを別ウィンドウで表示」で`#videoGrid`の要素そのものを`window.open`したウィンドウへ移す（配置・枠・背景・名前表示・ドラッグ操作がそのまま使える）。メイン画面には`#gridPlaceholder`（元に戻すボタン）を出す。ウィンドウを閉じる（pagehide）か「元に戻す」で戻す。
- 別ウィンドウに移すとタイル関連要素はそちらの文書に入るため、タイル・映像要素の取得はすべて`gridEl(id)`（両方の文書を探す）を使うこと。`document.getElementById`でタイルを取らない。
- 音声：別ウィンドウでは音声付き再生が自動再生制限で止められることがあるため、移している間はタイルの`<video>`をミュートにし、同じストリームをメイン画面の`#popAudioContainer`内の`<audio>`（`popAudio-<videoのid>`）で鳴らす（`syncPopAudio`）。ミュート・音量は`peerAudioEl(id)`経由で、表示中の方の要素に効かせる（`applyPeerMute`/`applyPeerVolume`）。
- 要素を別文書へ移すと`<video>`は一時停止するので`resumeGridVideos()`で再生し直す。合成録画の描画ループ（rAF）は配置エリアを表示しているウィンドウのものを使う（`recordLoopWin`）。スペースキーの早押しは別ウィンドウにも登録（`onBuzzHotkey`）。
- ボタンのクリックから開くのでポップアップはブロックされない想定。ブロックされた場合はテンプレート欄にメッセージを出す。

## タイマー（UC要望 2026-12-05「画面上に写せるタイマー機能」）
- 右パネルの「⏱ タイマー」タブ。カウントダウンのみ。**操作はホスト（`isRoomHost()`）だけ**、他の人は残り時間だけ見える（`renderTimerPanel`、`renderBuzzer`の先頭からも呼んでホスト交代に追従）。
- `rooms/{ROOM_ID}/timer: { on, setMs, durationMs, running, endsAt, remainMs }`。setMs＝ホストが決めた時間（リセット・0後の「もう一度」で戻る）、durationMs＝残りバーの100%（±ボタンで延ばすと増える）、動いている間は`endsAt`（サーバー時刻、`buzzServerNow()`）、止まっている間は`remainMs`。
- 表示は旧スコアボードと同じ方式：各端末が`timerCanvas`（1280×720）に描き`captureStream()`を映像タイル`tile-timer`（スロットの安定キー`"timer"`、MAX_PEERS以降）として出す。移動・サイズ・重なり順・トリミング・レイアウト同期・合成録画にそのまま乗る。`.timerTile`は名前・通信状況・枠を出さず（`frameOff`も付けて録画にも枠を描かない）、早押しの暗転からも除外。既定位置は`timerDefaultPos()`（上の真ん中、横は幅20%）。
- 見た目はA（大きな数字＋下に残りバー。UCがdailiesで選択 2026-12-05。B=リング・C=番組風のコードも`drawTimerCanvas(style)`に残してある、`TIMER_STYLE`）。残り10秒以下は赤、0で3秒点滅。描画は100msごと＋合成録画の各コマ（`drawRecordFrame`の先頭）、見た目が変わるときだけ描き直す（`timerLastDrawKey`）。
- 0になったら各端末で`playBuzzTones`の「ピッ・ピッ・ピー」（スピーカー＋録画音声）。終了から3秒以上たってから見た端末（途中入室など）は鳴らさない。

## スコアボードタイル（廃止）

- 2026-10-22にUCの判断で削除（各自のカメラの○×バッジで足りるため）。`rooms/{ROOM_ID}/scoreboard`はもう読まない。

## 録画（同時録画）

- 録画対象はチェックボックスで複数選べる（`recTargetGrid`/`recTargetSelf`/`recTargetScreen`、localStorageに保存）。「録画開始」でチェックしたものを**同時に**開始し（`activeRecorders`）、停止するとそれぞれ別ファイルになる。ファイル名はUC指定のルール（2026-09-27）で`YYYYMMDD_all_HH-MM.mp4`（レイアウト全体）／`YYYYMMDD_{名前}_HH-MM.mp4`（自分のカメラ）／`YYYYMMDD_{名前}(PC画面)_HH-MM.mp4`（自分のPC画面）。時刻は録画終了時刻（ローカル、`stopRecording`で`recordingEndedAt`に記録し全ファイル共通）。UCの指定は「00:00」だがWindowsは「:」不可なので「-」。名前のファイル名禁止文字は「_」に置換（`recordingFileName`）。
  - レイアウト全体：配置エリアの合成キャンバス＋全員の音声（`audioDest`）
  - 自分のカメラ：自分のカメラ映像＋**自分の声だけ**
  - 自分のPC画面：録画開始時に画面を選択（getDisplayMedia）。映像＋**自分の声だけ**（画面の音は取らない）
  - 個人録画（カメラ・PC画面）の「自分の声」は`ownVoiceTrack`＝ノイズ抑制・ゲート・EQ後、イントロクイズの曲を混ぜる前（`setupNoiseGate`で送信用とは別のdestinationに分岐）。通話音声・システム音声・曲は入れない（UCの要望、2026-09-27）。ミュート中は無音。
- **保存が遅い件**（UC報告 2026-12-22：約7GB・9ファイルがHDD(D:)で10分以上）：保存先へ`createWritable`で書くと、Chromeは`.crswap`の一時ファイルに書いてから本ファイルへ置き換えるので、同じディスクで2回書く。9本を同時に書くとHDDがシークの取り合い（ディスク使用率296%）。対策：`writeToRecSaveDir`を`recWriteChain`で1本ずつ順番に。SSD(C:)へ保存して後で移す方が速い。
- **2026-12-22 UC指示で再変更：保存先は録画停止のたびに毎回選ぶ**（前回のフォルダが最初に開く。`ensureRecSaveDir`は覚えたフォルダを自動では使わない。キャンセル・選べない（共有の「停止」など操作なしで止まった）ときはダウンロード）。開始時にはピッカーを出さず`recSessionStartedAt`だけ控え、`startRecSession`は停止のクリックで呼ぶ（サブフォルダ`YYYYMMDD/HHMM_録画`は従来どおり）。**保存中の表示**：上のバーの`#recSavingChip`が、停止から全ファイル（MP4・声のWAV）を書き終えるまで黄色で「💾 保存中…（N件 保存済み）閉じないでください」、終わると緑で「✅ 保存しました」を8秒（`recSaveTasks`/`recSaveInflight`、`updateRecSavingChip`）。下の2026-12-20・12-15の記述の「開始のクリックで選ぶ」「覚えたフォルダを使う」は古い。
- **保存先フォルダ**（UC要望 2026-12-15「最初に保存する所を選んだら後のファイルも同じフォルダへ」。2026-12-20 UC指示で**録画開始のクリック**に変更し、録画1回ごとのサブフォルダも作る＝dailiesでB案）：録画開始のクリック中（`startRecording`→`startRecSession`）に`ensureRecSaveDir`でフォルダを1回選ぶ。選んだフォルダの中に`YYYYMMDD/HHMM_録画[(2)]/`を作り（`recSessionDir`）、同時録画のMP4・声のWAVは全部そこへ入る（復元で保存するファイルは、同じ画面で直前に録画していればそのサブフォルダ、なければ選んだフォルダ直下）。停止時にはピッカーを出さない。テスト：テスト環境の`test_save_dir.js`（ピッカーをOPFSに差し替え）。以下は2026-12-15時点の元の説明：停止のクリック中に`ensureRecSaveDir`でフォルダを1回選ぶ（`showDirectoryPicker`、ハンドルはIndexedDB `recSaveDirDB`に覚えて次回も使う。許可が切れていれば停止クリックで取り直し）。以降のMP4・WAV・復元は`addRecordingDownload`が同じフォルダへ書く（同名は`(2)`）。選ばない・非対応・失敗時は従来のダウンロード。
- 「システム音声を使う」とPC画面の録画は、どちらも画面共有ダイアログから取るので**1回の選択で両方に使う**。システム音声はレイアウト全体の録画にだけ使い、「システム音声＋自分のマイク」にする。
- 選んだ画面の共有を停止すると録画全体を止める。全部のonstopが終わったら描画ループと画面共有を片付ける（`finishRecordingSession`）。
- 画質：カメラは1920×1080・30fps（ideal）で取り込み、通話へは`applyCameraSenderParams`で`scaleResolutionDownBy`（取り込み高さ/360）・`maxFramerate`30・500kbpsに縮めて送る（自分のカメラの録画だけ高画質になる）。送信fpsはレイアウト録画の30fpsと揃える（UC報告 2026-10-17「録画で相手の映像が少しかくつく」：以前の24fpsだと30fpsの録画に入れたとき4コマに1回同じ絵が続いていた。2タブの録画で相手タイルの「前のコマと同じ絵」が約25%→8〜16%に減ることを確認。残りはテスト環境（headless）由来で自分のタイルでも1〜28%とばらつく）。ビットレートは1コマあたりの画質を保つため400→500kbps。レイアウト全体は表示サイズに関係なく常に1920×1080のキャンバスに描く。ビットレートは明示（レイアウト8Mbps・カメラ4Mbps・PC画面8Mbps、音声128kbps。ブラウザ既定だと低い）。
- 形式はMP4（H.264 High@L4.0 `avc1.640028`＋AAC `mp4a.40.2`、`pickMimeType`）。編集ソフトで読めるようにするためのUC要望（2026-09-27）。ChromeのMediaRecorderが書くMP4は**フラグメント形式**（moof/mdatの繰り返し）でDaVinci Resolve（無料版）が読み込めないため、停止時に`remuxFragmentedMp4`で通常のMP4（ftyp→moov→mdat、moovにstts/ctts/stss/stsc/stsz/co64、1チャンク＝1サンプル、トラックの開始差はelstの空編集）へ並べ替えてから保存する。再エンコードなし・元Blobを`slice()`で参照するのでメモリはほぼ増えない。変換に失敗したら元のBlobを保存。PyAV（FFmpeg）で元ファイルと同じフレーム数・PTSでデコードできることを確認済み。MP4非対応ブラウザではWebMにフォールバックし、拡張子も`recorder.mimeType`に合わせる。
- 停止すると各ファイルを自動でダウンロードする（`onstop`でリンクを`click()`）。リンクは取り直し用に一覧へ残す。同時録画で複数ファイルになるとき、Chromeは初回だけ「複数ファイルのダウンロード」の許可を求める。
- **録画データはディスク（OPFS）に逐次書き込む**（UC報告 2026-10-15「録画中に通話から落ちて録画が取れない」への対策）：以前はメモリに溜めていたため、長時間・同時録画（8+4+8Mbpsで1時間約9GB）でタブがメモリ不足で落ち、録画も全部消えていた。
  - `recorder.start(1000)`で1秒ごとにデータを受け取り、録画ごとのWorker（`REC_WORKER_SRC`、Blob URL）が`createSyncAccessHandle`でOPFSの`rec/{開始時刻}_{kind}.{ext}`へその場で書き足す（3秒ごとにflush）。`createWritable`は閉じるまで確定しない（落ちると消える）ので使わない。書き込みの順番は`rec.writeChain`で保つ。
  - **`videoKeyFrameIntervalDuration: 2000`が必須**（`REC_KEYFRAME_MS`）。指定しないとChrome（154で確認）はMP4の断片を停止まで出さず、timesliceを付けても最初の1KBしか届かない＝全部メモリに抱える。落ちたときに失うのは最後の約2秒。
  - 停止時はOPFSの`File`（ディスク上）を`remuxFragmentedMp4`に渡す（`slice`で読むのでメモリは増えない）。OPFSが使えない・開けない・書き込みに失敗したときは、それ以降をメモリ（`rec.chunks`）に溜め、停止時に「ディスクの分＋メモリの分」をつなぐ（`openRecordingFile`がnullを返す）。
  - ファイルの情報はlocalStorage `recFiles`（`{名前: {kind, who, ext, startedAt, done}}`）。録画中はWeb Lock `rec:{名前}`を持つ（同じPCの別タブが録画中のファイルを消したり「途中で終わった録画」と誤認したりしないように）。
  - 起動時の`checkLeftoverRecordings`：保存済み（done）のファイルは30分以上たったものから消す（直後はダウンロードがまだ読んでいる可能性）。doneでない＝途中で落ちた録画は画面上部に案内（`#recRecoveryBanner`、`showRecoveryBanner`）を出し、「保存」で並べ替えてダウンロード（ファイル名の時刻はファイルの最終更新時刻）、「削除」で消す。末尾が欠けたファイルは`remuxFragmentedMp4`がmdatの外を指すサンプル以降を捨てて読める部分だけにする（`findMdat`は二分探索）。
  - 録画中にタブを閉じる・再読み込みしようとすると`beforeunload`で確認を出す。録画開始の準備中は`recStarting`で二重開始を防ぐ。
  - テスト：puppeteerで録画中に`chrome://crash`へ移動するとタブが落ちる。開き直して案内から保存し、PyAVで通常のMP4（ftyp→moov）としてデコードできることを確認済み（途中で切ったファイルも）。

## 人ごとの声（WAV）（UC要望 2026-12-12「参加者一人一人の声を別々のファイルで」。形式はUC指定でWAV、DaVinci Resolve無料版用）
- 「録るもの」の「人ごとの声(WAV)」（`recTargetVoices`、既定OFF）。MP4の録画には手を入れず、同じ録画開始/停止で**横に**録る（`prepareVoiceRecording`→MP4の`start`直後に`beginVoiceRecording`、`stopRecording`から`stopVoiceRecording`）。これだけでも録れる（MP4なし）。
- 1人1ファイル、48kHz・16bit・モノラル。ファイル名`YYYYMMDD_{名前}(声)_HH-MM.wav`、画面共有の音は`{名前}(画面の音[n])`。人の区別は名前（入り直しても同じファイルに続く）。
- 中身：相手＝`connectAudioSource`の受信音声（混ぜる前。この端末に届いている音そのもの＝声のルームの影響を受ける、聞こえる音量・ハンデの遅れはかからない）。自分＝`ownVoiceTrack`（個人録画と同じ）。`connectAudioSource`から`voiceRecOnSource`ですぐつなぎ、1秒ごとの`voiceRecPoll`で抜けた人・自分の声のトラックの作り直しを拾う。
- 全員のファイルは録画開始〜停止の同じ長さ（途中参加・抜けていた間は無音）。AudioWorklet（`VOICE_TAP_SRC`）が`currentFrame`付きで100msずつ送り、Worker（`VOICE_WORKER_SRC`）がOPFS `rec/{開始}_voiceN.wav`にサンプル位置で書く（ヘッダーは3秒ごとに更新）。`recFiles`（kind `"voice"`）・Web Lockは既存の録画と共通なので、落ちたら復元の案内に出る（`wavWithFixedHeader`で長さを直して保存）。OPFSが使えなければWorker内のメモリに溜める。
- テスト（2026-12-12）：本番とは別フォルダの`撮影企画_テスト環境`（server.js＝偽のデータベース＋localhost、puppeteer-coreで3人・各自違う周波数の音）。WAV同士は同じ長さ、MP4の音声との位置ずれ0〜8ms、抜けて入り直しで同じファイルに無音を挟んで続く、録画中にタブを落としても復元で読めるWAVになることを確認。

## システム音（WAV）（秋雨さん要望 2026-12-28「録画ツールの音だけ別個にしたい」）
- 「録るもの」の「システム音(WAV)」（`recTargetSystem`、既定OFF）。**このツール自身が鳴らす音だけ**（早押し・正解／不正解・サイコロの効果音、イントロクイズの曲）を`YYYYMMDD_システム音_HH-MM.wav`（48kHz・16bit・ステレオ）に保存。画面共有のダイアログは出ない。声・画面共有の音・Discordなどは入らない。これだけでも録れる。
- 仕組み：ツールの音は必ず`connectToolSound(node)`でスピーカー・`audioDest`・`toolSoundBus`の3つへ出し、`toolSoundBus`を人ごとの声と同じ仕組みで録る（`voiceRec`の`wantSystem`、tapIdは`"system"`、`recFiles`のkindは`"system"`、復元も同じ）。**新しい効果音を足すときも`connectToolSound`を使うこと**（直接`destination`へつなぐとWAVに入らない）。
- **イントロ曲は、曲を流している人のPCで録ったときだけ入る**（ほかの人には曲が流している人の声と混ざって届くので分けられない）。効果音は各端末で鳴らしているので誰のPCで録っても入る。
- 時間：声のWAVとは同じ開始位置・同じ長さ（サンプル単位）。MP4の音とのずれは実測で通常-1〜+9ms（「システム音声を使う」併用時は+19ms）、1本の中では一定で、5分録画でも広がらない（-1.3〜0ms）。
- 経緯：同日の最初の版（685b732）は画面共有ダイアログでPCの音を取る方式だったが、意図と違ったので置き換えた。「画面全体」＋`restrictOwnAudio`はChromeの音が丸ごと除かれ、撮影ツール自身のタブは選択肢に出ない。
- テスト：`撮影企画_テスト環境`の`test_system_wav.js`→`analyze_system_wav.py`。効果音は同じ波の繰り返しなので、時間のずれは`click_song.wav`（1秒ごとに違う雑音）で測る。

## 一括録画（廃止）

- 2026-09-23にUCの判断で一括録画（各自ローカル録画・同期合図）は削除した。ホスト判定は`isRoomHost()`（最初に入室した人）として早押しで引き続き使用。

## 表示オプション（この端末のみ・localStorage保存。今は右パネルの「配置」「背景・枠」タブにある）

- **（廃止）名前表示ON/OFF**：`#videoGrid.hideNames`クラスで`.nameLabel`（各タイル右下）をCSSごと隠す。テキストは常にDOMへ設定しておき、表示/非表示だけを切り替える。
- **早押しの演出・サイコロの出目の表示ON/OFF**（UC要望、2026-10-04）：「早押しの演出を表示」「サイコロの出目を表示」（localStorage `showBuzzFx`/`showDiceFx`、既定ON）。OFFだと`#videoGrid.hideBuzzFx`/`.hideDiceFx`で、配置エリアのカットイン・○×・回答者の金枠（`#videoGrid:not(.hideBuzzFx) .tile.buzzAnswer`なので金枠とz-index: 50の最前面化の両方が止まる）／サイコロの出目を隠し、合成録画にも描かない。この端末だけの設定で、早押し・サイコロ自体（パネル・履歴・効果音）はそのまま使える。
- **グリッドスナップ（正方形のマス目）**：横を`gridSnapCols`等分（「マス目 横○分割」4〜128、既定32、localStorage `aiJinroGridCols`）し、縦も同じピクセル幅で刻む（`snapX`/`snapY`。縦の刻み%＝横の刻み%×配置エリアの幅/高さ）。配置エリアが16:9なので、%で同じ刻みにすると長方形になってしまうため。「線を表示」で`#gridLinesOverlay`（CSSのlinear-gradient、pointer-events:none）にマス目を描く。録画（合成キャンバスは`.tile`だけ描く）には入らない。配置エリアのサイズが変わると`ResizeObserver`で線を引き直す。
- **背景画像**：選択した画像をlocalStorageにdata URLで保存し、`#videoGrid`の`background-image`に設定（`applyBgImage`）。
- **枠画像（PNG）**：各タイル内の`.frameOverlay`（z-index最上位・`pointer-events:none`）にdata URLを設定して重ねる（`applyFrameImageToTile`/`applyFrameImageToAllTiles`）。表示ON/OFFは`#videoGrid.showFrame`で制御。
- **タイルごとの枠ON/OFF**（UC要望、2026-09-28）：操作パネルの「枠」列のON/OFFで、タイルごと（カメラ・画面共有）に枠を消せる。`.tile.frameOff`をCSSで隠す（`applyFrameState`、`renderGrid`の最後で毎回適用）。再入室でpeerIdが変わっても残るよう「名前＋画面共有の番号」（`frameTileId`＝名前＋`key`のpeerId以降）をlocalStorage `aiJinroFrameOffTiles`に保存。
- **枠もレイアウト同期する**：以前は枠がこの端末だけの設定で同期されず、追従側で枠が消えていた。リーダーの枠画像は`layoutFrame/{leaderId}`（背景と同じく別ノード、透過を残すためPNGで最大1920×1080、`publishLeaderFrame`）、表示ON/OFFとタイルごとのOFFは`layouts/{leaderId}/frame`（`{show, off:[frameTileId...]}`）で送る。追従中は`followingFrameImage`が非undefinedになり、`effectiveFrameSettings()`がリーダーの設定を返す（枠ボタンは押せない）。追従をやめると自分の設定に戻る。RTDBは配列をオブジェクトで返すことがあるので`off`は`Object.values`で読む。
- **枠は録画にも入る**（2026-09-28）：合成録画（`drawRecordFrame`）で、各タイルの映像を描いた直後に、画面と同じ条件（`#videoGrid.showFrame`・`.frameOverlay.hasImage`・`.frameOff`でない）で`frameImageEl`をオーバーレイの範囲に重ねる。`frameImageEl`は`syncFrameImageEl`で表示中の枠（追従中はリーダーの枠）に合わせる。
- **録画は画面の重なり順どおり**（2026-09-28）：`drawRecordFrame`はタイルを計算後のz-index（`getComputedStyle`。早押しの回答者強調`.buzzAnswer`のz-index: 50 !importantも反映）の小さい順（同じ値はDOM順）に描く。以前はDOM順で、「最前面へ」などの重なり順が録画に反映されていなかった。
- **自分の枠（人ごとに別の枠）**（UC要望、2026-09-28）：「自分の枠(PNG)を設定」で各自が自分のカメラタイル用の枠を選ぶ。PNGのまま最大1920×1080に縮めてlocalStorage `aiJinroMyFrameImage`に保存し、入室時・変更時に`rooms/{ROOM_ID}/memberFrames/{peerId}: { dataUrl, updatedAt }`へ書く（`publishMyFrame`、`onDisconnect`で削除。membersとは別ノードにして大きな画像を毎回配らない）。全員が`listenMemberFrames`で購読する。タイルの枠は`frameUrlForKey`で決め、自分の枠を設定している人のカメラタイルはその枠（レイアウト追従中でも）、それ以外のタイル・画面共有・スコアボードは従来の枠（「共通の枠」＝`effectiveFrameSettings().url`。追従中はリーダーの共通の枠）。枠を表示ON/OFFとタイルごとのOFFは従来どおり見る側（追従中はリーダー）の設定に従う。合成録画は`tile.frameImage`（枠URLごとに共有する`Image`、`frameImageFor`）を描く。
- **無音警告のレイアウト固定**：`#gateWarning`は常にDOMに存在させ、`display`ではなく`visibility`（`.show`クラス）で切り替える。これにより表示/非表示で他要素の行がずれない。
- **聞こえる音量（相手ごと）**：操作テーブルの「聞こえる音量」スライダー（0〜200%、2026-10-24に上限を100→200）で、この端末で聞こえる相手の音量を変える。100%以下は`<video>.volume`。ミュートとは独立。再入室でpeerIdが変わっても残るよう**名前をキー**にlocalStorage（`peerVolumes`）へ保存。100%超は`<video>.volume=0`（再生は続ける）にして、同じストリームを`createMediaStreamSource`→ゲイン（v/100）→リミッター（DynamicsCompressor -3dB/20:1）→`audioCtx.destination`で鳴らす（`peerBoosts`、`applyPeerVolume`）。ミュート中はゲイン0、`disconnectAudioSource`で片付け。録画（`audioDest`）は増幅しない。注意：Chromeではこの経路の音にエコーキャンセルが効かないことがあるので、100%超はヘッドホン前提（以前はこの理由で増幅していなかった。UC要望で追加）。スライダー操作中は行のドラッグ並び替えを始めない（`volSliderActive`）。
- **タイルの重なり順（手動）**：操作テーブルの各行に「⬆最前面へ/⬇最背面へ」ボタンを持つ（画面共有タイルの行も含む）。`bringTileToFront`は現在の全タイルの最大z-indexを都度計算して+1する（固定カウンタ方式だと、スロット番号由来の既定z＝`idx+1`を追い抜けないバグがあったため修正済み）。`sendTileKeyToBack`は他タイルの最小z-index-1を設定する。

## カメラオフ＝タイル非表示

- 入室画面の「カメラOFFで入室」「マイクをミュートして入室」（localStorage `joinCamOff`/`joinMicMuted`に保存）。デバイスは取得したまま、members登録前にトラックを`enabled=false`にする（入室後の📷/🎤ボタンと同じ仕組みなので、後からONにしても再交渉不要）。

- 「表示/非表示」ボタンは廃止。カメラがオフの参加者はタイルごと非表示にし、真っ黒な枠を出さない（`applyCameraVisibility`、`renderGrid`の最後で毎回適用）。音声は再生し続ける。
- 自分のカメラON/OFFは`members/{myId}/cameraOn`に書き込み、全員の画面で同じタイルが消える。相手の行の「📷 オフ」はこの端末だけでそのタイルを隠す（`locallyHiddenVideoPeers`）。
- レイアウト同期のデータから`hidden`は削除した（表示/非表示は各端末がカメラ状態から決める）。

## サイコロ（オプション機能）

- 「🎲 サイコロ」パネルの「サイコロを使う」で`dice/config/enabled`を切り替える（誰でもON/OFF可。早押しと違いホスト制ではない）。ONの間だけ振る操作欄と出目の表示が全員に出る。
- 「個数d面数」（NdM）で指定（`parseDiceNotation`。`d20`＝1個、全角の「２Ｄ６」も可。個数1〜100・面数2〜10000）。よく使うものはボタン（1d6/2d6/3d6/1d8/1d10/1d20/1d100）。最後に使った指定はlocalStorage `diceNotation`。
- 出目は**振った人の端末**で`crypto.getRandomValues`（棄却法で偏りなし、`rollDie`）で決め、`dice/log`へpushする。全員が同じ値を表示する。
- 表示は配置エリア内の`#diceOverlay`（上部中央。別ウィンドウ表示にも一緒に移る）。届いた瞬間に約1.2秒ランダムな目で転がる演出→確定（効果音は`playBuzzTones`なので合成録画の音声にも入る）→「表示 ○秒」（既定8秒、localStorage `diceShowSec`）で消える。21個以上は出目を並べず合計だけ。入室時点で既にあったログは演出しない（`diceSeenIds`）。
- 合成録画には`drawDiceOverlayOnCanvas`で画面と同じ見た目を描く（`drawRecordFrame`の最後）。
- **立体ダイスの演出**（UC要望、2026-10-08。自作ゲーム「サイトリー」（`D:\遊ぶところ\ゲーム制作\サイトリー\saitory.html`のDGL）の演出を移植）：three.js r128（cdnjsのclassic script）で、配置エリア全体に重ねたWebGLキャンバス`#diceStage`（`Dice3D`）にダイスが下から転がってきて跳ね、出目の面を上にして止まる。形は面数で決める（4=四面体／6=立方体／8=八面体／10=十面体（五角の凧形、`d10Geometry`で自作）／12=十二面体／20=二十面体／100=ゾッキヘドロン風の球（UC指示 2026-10-09。10面2個の振り方ではなく100面ダイスで、とのこと。球にフィボナッチ球面配置で1〜100の面を置き（`ballInfo`）、止まるときは出目の面を真上ではなくカメラの方へ向ける（`toCamera`。斜め上から見るので真上だと端に寄る）。着地したら出目の面を金色・1.3倍にする（`highlight`）。1個でも大きめ（S×1.5）・間隔は2.35倍）／それ以外（d2・d3など）=立方体で上の面に出目、他の面は適当な数）。着地まで`DICE_ROLL_ANIM_MS`（1.9秒）、着地のたびに「カッ」（`clack`、`audioCtx.destination`と`audioDest`へ）。31個以上（`DICE_3D_MAX_COUNT`）やthree.jsが読めないときは従来の平面の演出。立体のときは上の結果の箱（「◯◯が NdM を振った」）は出さず、ダイスだけ（UC指示 2026-10-09。画面も録画も。`renderDiceOverlay`／`drawDiceOverlayOnCanvas`で`use3d`なら箱を作らない。結果は各自のカメラの出目バッジとログで分かる）。平面の演出（31個以上など）のときは従来どおり箱を出す。止まった絵は表示秒数のあいだ残し、`hideDiceOverlay`で`Dice3D.clear()`（フェードアウト）。
  - キャンバスは`#videoGrid`の中なので別ウィンドウ表示にも一緒に移る。描画はrAF（`gridWin()`）とメイン画面の`setInterval`の両方から進める（別ウィンドウのrAFが止まっても最後は出目の面で止まるように。ヘッドレスの別ウィンドウでrAFが止まって途中で固まったのを確認して追加）。
  - 合成録画は`Dice3D.drawTo`で`#diceStage`をそのまま描く（`preserveDrawingBuffer: true`。配置エリアが小さくても録画がぼやけないよう、ピクセル比を1920/幅まで上げる）。表示オプション「サイコロの出目を表示」OFFでは`#diceStage`も隠れ、録画にも描かない。
- 履歴はパネルに直近30件（`limitToLast`）、「結果をコピー」にも出力する。
- **各自のカメラに結果を表示**（UC要望、2026-10-07。○×のバッジと同じ仕組み）：サイコロを使っている間、カメラタイルの右上（既定。UC指示で2026-10-08に左上から変更）に、その人が最後に振った**結果だけ**（1個なら出目、2個以上なら合計の数字のみ。NdMや個々の出目は出さない、UC指示）を出し続ける（`.diceBadge`、`updateDiceBadges`。`renderGrid`とサイコロのログ・設定の購読から更新）。人の対応は名前（`diceLatestByName`、`fbKey(名前)`）。新しく振られた結果は、中央の転がる演出が確定するのと同時（`DICE_ROLL_ANIM_MS`後、`revealDiceBadge`）に差し替える（それまでは前回の結果のまま）。入室時点のログからも最新の結果を出す。○×制のバッジ（同じく右上）と重なるときは、出目を○×のすぐ下にずらす（`stackDiceBadgeUnderMb`。ドラッグで位置を決めた出目はそのまま。`updateMbBadges`の最後でも置き直す）。ドラッグで移動・ダブルクリックで元の位置、位置はlocalStorage `diceBadgePos`・レイアウト同期は`layouts/{id}/diceBadge`、録画にも描く。○×と共通の部品：`makeTileBadgeDraggable(badge, tile, kind)`（kind＝`{posMap, syncField, save}`）・`applyBadgeKindPos`・`drawTileBadgeOnCanvas`（背景色のあるspanは箱も描く）。表示オプションの「出目をカメラに表示」（localStorage `showDiceBadge`、既定ON、この端末だけ）で消せる。

## 早押し（オプション機能・第一弾）

- **ホスト（司会）の決め方**：各自が早押しパネルの「ホスト（司会）になる」にチェックすると`buzzer/host/name`に自分の名前を書き込み、ホストになる（後からチェックした人に交代。観戦者チェックと同じ操作感）。名前で持つので再読み込みしてもホストのまま。チェックを外すと指定解除。指定が無い／指定された名前の人がルームにいないときは、最も早く入室した人が代行する（`isRoomHost()`）。
- ホストが「早押しを使う」をONにすると全員に早押しパネルが出る（`buzzer/config/enabled`）。判定・状態遷移・設定の書き込みはホスト端末だけが行う。
- **公平性**：押下時刻は各自の`Date.now() + serverTimeOffset`（押した瞬間のサーバー時刻換算）で記録し、届いた順ではなくこの時刻順で順位を決める。最初の押下が届いてから`BUZZ_WINDOW_MS`（500ms）は他の人の押下も受け付け、その後ボタンをロックしてホストが回答者を確定する（`hostAssignAnswerer`）。同時刻は`recv`（サーバー受信時刻）→peerIdで決める。
- **phase**：押し直しの単位。誤答したら`phase+1`で全員押し直し（誤答した人も押せる。UC指示 2026-10-11で誤答ロック＝`lockedOut`への追加を廃止。`lockedOut`を読む処理は残っているが常にnull）。`question`は問題番号で、「次の問題へ」で`phase`とともに進み、`presses`と`lockedOut`を消す。「押し直し」は問題番号を変えずに同じ処理（押下記録・回答権・誤答ロックを消す。得点は変えない）を行う（`hostResetBuzzQuestion(false)`）。受付開始・お手つき判定は仕様で不要とされたため無い（リセット直後から押せる）。
- **判定後はすぐ押せる状態に戻す**（2026-09-26 UC指示）：正解 → 得点を加えてそのまま次の問題へ（`hostResetBuzzQuestion(true, {judge})`、イントロクイズも次の曲へ）。不正解 → 回答者（チーム戦ならチーム）を`lockedOut`に入れ、同じ問題のまま`phase+1`で押し直し。2着以降へ回答権を回す処理は廃止した。
- **チーム戦**：`members/{id}/buzzTeam`（各自が入力、localStorageにも保存）。チーム戦中は同じチームは1枠として扱い、誤答・勝ち抜け・失格もチーム単位。チーム未入力の人は個人扱い。
- **スコア**：再入室でpeerIdが変わっても残るよう**名前キー**（`fbKey(name)`）で保持。チーム合計は各人のteamから集計。ホストは+1/−1で手動修正でき、「スコアを全消去」は2回押しで実行（confirmダイアログは使わない）。ボタンはホスト操作の判定ボタン（○×・押し直し・次の問題へ）のすぐ下に常に出す（UC要望 2026-10-10。以前は折りたたみの「ルール設定」の中で見つけにくかった）。
- 回答者が押した後に退室しても、押下記録の名前で判定・得点できる（`buzzNameOf`）。
- 制限時間は表示と時間切れ音のみで、自動で不正解にはしない（判定はホスト）。
- **押下のP2P即時通知**：各ピア接続に`negotiated: true, id: 0`のデータチャネル`buzz`（順序保証なし・再送2回）を接続作成時に両側で作り、押した瞬間に`{t:"press", phase, at, name, team}`を直接送る。受信側は`buzzFastPresses`に入れて`buzzCurrentPresses()`でFirebaseの記録とマージする（Firebaseの記録が正式・後から上書き）。FirebaseのRTDBはシンガポールにあり往復が遅いため。同一PCの計測でFirebase経由89ms→P2P 9ms。旧バージョンのクライアントとも接続できることを確認済み（旧側はチャネルを作らないので、その相手にはFirebase経由のみで届く）。
- **押した瞬間の即時演出**：誰かの押下がRTDBで届いた瞬間に、全員の端末でピンポーン＋名前のカットイン＋タイルの金色強調を出す（ホストの回答者確定＝受付窓の500ms＋往復を待たない。押した本人の端末は送信前に即時）。2着以降の押下は短い「ピッ」。受付窓の間に、演出済みの人より早い時刻の押下が届いたときは音を鳴らさず表示だけ差し替え、回答者確定時に演出済みの人と同じなら鳴らし直さない（`handleNewBuzzPresses`/`announceBuzzPress`/`buzzAnnounced`）。
- **演出**：回答権が決まる（誤答で次の人に移る等）とタイルを強調する＋ピンポーン（強調はUC選択 2026-11-17で「白⇔赤に0.8秒周期で点滅する太い枠（`buzzAnswerBlink`）＋回答者以外のカメラを暗く（`#videoGrid.buzzFocus`で`brightness(0.38)`、画面共有は問題を映すので暗くしない）」に変更。以前の金色の光は黄色い枠の人だと見分けられなかった。録画は`drawBuzzerOverlayOnCanvas`で同じ色の枠、`drawRecordFrame`で暗くするタイルに黒62%を重ねる（`buzzDimsTile`））（名前のカットインはUC指示 2026-10-11で廃止。`showBuzzCutin`は音だけ。勝ち抜け・失格のカットインも同日廃止）。正解/不正解は画面中央に○/×＋効果音（UC指示 2026-10-10でリポジトリのMP3 `クイズ正解2.mp3`／`クイズ不正解1.mp3`を鳴らす。`BUZZ_JUDGE_SOUND_FILES`、`ensureAudioGraph`でAudioContextを作ったときに`loadBuzzJudgeSounds`で読み込み、`playBuzzSample`で再生。読み込めていなければ従来の合成音）。効果音は`audioCtx.destination`と`audioDest`の両方へ出し、合成録画キャンバスにも枠・カットイン・○×を描く（`drawBuzzerOverlayOnCanvas`）。入室時点の状態では演出しない。
- 「結果をコピー」に早押しの履歴（問題ごとの判定と着順・時間差）とスコアを出力する。
- **方式の切り替え（得点制／○×制）**（UC要望、2026-10-05）：ホストの設定欄「方式」で`buzzer/config/scoreMode`（`"points"`＝従来の得点制・既定／`"marubatsu"`＝○×制）を切り替える。○×制では正解数＝○・誤答数＝×として表示し、勝ち抜け・失格は`maruWin`（○N個で勝ち抜け、既定7）・`batsuOut`（×N個で失格、既定3）で決める（0=なし）。得点制の`winPts`/`maxWrong`とは別の設定（`buzzJudgeStats`が方式ごとに見分ける）。記録はどちらの方式でも同じ`scores/{nameKey}`の`points`/`correct`/`wrong`に加算するので、途中で切り替えても失われない。
- ○×制の表示：パネルのスコア表は○/×を目標数ぶんの枠で並べ（`buzzMarksHtml`）、並び順は固定（UC指示 2026-11-28：点数順に自動で入れ替わるのはやめる）。参加者タブの並び（`slotByName`のカメラのスロット順）→名前順。チーム戦もチームの中で一番前の人の順。どちらの方式も同じ（「結果をコピー」の文章だけは点数順のまま）。ホストの修正ボタンは○と×をそれぞれ±1（`hostAdjustBuzzScore(key, delta, field)`）。点数制でも修正ボタンは○±1・×±1・点±1を出す（2026-11-27修正。点数制のカメラのバッジは○×の数なので、以前の「点だけ±1」では直してもバッジが変わらなかった）。点数制で○・×を直すと判定と同じだけ点も動く（○1つ＝`ptsCorrect`、×1つ＝−`ptsWrong`）。スコア表には記録の無い参加者（観戦者以外）も最初から0で出し（`buzzScoreRowsWithMembers`）、修正ボタンを押すとその場で記録を作る（UC要望 2026-11-27。以前は回答した人しか表に出ず直せなかった）。スコアボードのタイルも○×の列で描き、失格は薄く表示（`drawScoreboardMbRow`）。
- **点数制でも各自のカメラに「○3 ×1」を表示**（UC指示 2026-10-21。点数は出さず○×の数だけ、既定は**右下**。2026-10-22に○が上・×が下の縦積み、○×制の約2倍の大きさに）：同じ`.mbBadge`を使い、点数制のときは`.pointsMode`（CSSで`top:auto; bottom:4%`、`font-size: clamp(18px, 8.4cqw, 112px)`）＋`pointsBadgeHtml`。ドラッグ・位置の保存（`mbBadgePos`、○×制と共通）・レイアウト同期・録画・表示ON/OFFは○×制と同じ。位置を持つと上からの距離になるので`applyTileBadgePos`/ドラッグで`bottom: auto`にする。2026-10-24：○×はフォントだと○が×よりずっと大きく見えるので、**図形で描く**（`.pbIcon.pbO`＝枠線の円、`.pbIcon.pbX`＝疑似要素2本の棒。`data-shape`付きの空span）。録画は`drawTileBadgeOnCanvas`が`data-shape`のspanを円・線で描き、縦位置は隣の数字の中心に合わせる。
- **カメラのバッジの中身・出す人を選べる**（UC要望 2026-12-22。この端末だけ・localStorage）：早押しタブの「配置エリアに出すもの」に「カメラに出す中身」（`mbBadgeMode`＝`marks`○×の印／`score`点数だけ。`scoreOnlyBadgeHtml`、`.scoreNum`の白い数字を右下に。方式（得点制／○×制）に関係なく使え、チーム戦はチームの点数）と「カメラに出す人」（`mbBadgeHidden`＝fbKey(名前)→true、`renderMbBadgePeople`。外した人のバッジは出さず録画にも描かない）を追加。テスト：テスト環境の`test_badge.js`。
- **各自のカメラに○×を表示**（UC要望、2026-10-07）：○×制の間、参加者（観戦者以外）のカメラタイルの右上に、その人（チーム戦ならチーム）の○の列・×の列（目標数ぶん、まだの分は薄く）と勝ち抜け／失格の札を重ねる（`.mbBadge`、`updateMbBadges`。`renderBuzzer`と`renderGrid`から更新）。大きさはタイル幅に追従（`.tile`に`container-type: inline-size`、`cqw`）。ドラッグでタイル内を移動（タイルの移動にはしない）、ダブルクリックで右上に戻す。位置は人ごと（`fbKey(名前)`）に`{ax:"l"|"r", x, y}`（近い方の左右の辺・上からの距離、タイルに対する割合）でlocalStorage `mbBadgePos`に保存し、レイアウト同期のリーダーは`layouts/{id}/mbBadge`で配る（追従中はリーダーの位置を使い、ドラッグ不可）。合成録画にも描く（`drawTileBadgeOnCanvas`：画面の各spanの位置・色を写す。サイコロの出目のバッジと共通）。表示オプションの「○×をカメラに表示」（localStorage `showMbBadge`、既定ON、この端末だけ）で消せる。
- **勝ち抜け・失格の演出**：判定でその人（チーム）が勝ち抜け・失格になったら、ホストが`judge.result`（`"win"`/`"out"`）と`judge.label`を書き込み、全員の端末で○×の後に効果音を出す（「◯◯ 勝ち抜け！」「◯◯ 失格…」のカットインはUC指示 2026-10-11で廃止）（得点制の点数先取・誤答失格でも同じ）。

## 既知の制約

- 実カメラ・実マイク・画面共有ピッカーはブラウザのネイティブ許可ダイアログを伴うため、ブラウザ自動操作だけでは動作確認が完結しない。コード変更後は実機（複数タブ/複数人）での確認が必要。

## ノイズ抑制の設定の保存

- ノイズ抑制のON/OFF・強さ（%）・EQのON/OFFとバンドごとのゲインは、端末ごとにlocalStorage `noiseSettings`（JSON）へ保存し、次回の読み込み時に復元する（`saveNoiseSettings`）。変更のたびに保存。以前は毎回既定値（ON・20%・EQ OFF）に戻っていた（UCの要望、2026-09-27）。

## 自分のカメラのズーム（配信画面用）

- 自分のカメラのタイル上でホイール＝ズーム（カーソル位置を中心、100〜400%）、Shift＋ドラッグ＝映す位置の調整（タイル移動より優先。`attachCamZoomHandlers`を`makeDraggable`より先に登録し`stopImmediatePropagation`）。操作パネルの自分の行にも－/＋/↺。設定はlocalStorage `camZoom`（`{z, cx, cy}`、cx/cyは切り抜き中心の0〜1）。UC要望（2026-09-27）。
- 実装は**送信するカメラ映像そのものを切り抜く**（`setupCameraZoom`：MediaStreamTrackProcessor→`new VideoFrame(frame, {visibleRect})`→MediaStreamTrackGenerator。座標・サイズは偶数に丸める）。この`camSendTrack`を送信と自分のタイルに使うので、相手の画面・レイアウト録画にもそのまま反映される。1080p取り込みから切り抜いてから`applyCameraSenderParams`で360pに縮める（縮小率は切り抜き後の高さ`camCropHeight`基準）ので、ズームしても画質が落ちにくい。
- **ズーム固定**（UC要望、2026-10-02。うっかりホイールでズームしてしまうため）：ズーム操作の横の「🔓 ズーム固定／🔒 ズーム固定中」。ONの間はタイル上のホイール・Shift＋ドラッグ・－/＋/↺が効かない（ホイールはpreventDefaultしないのでページが普通にスクロールする。Shift＋ドラッグは通常のタイル移動になる）。設定はlocalStorage `camZoomLock`（"1"/"0"、既定OFF）。
- 「自分のカメラ」の個人録画は`localStream`の元トラックなので**ズームも左右反転もしない**。非対応ブラウザ（Processor/Generatorが無い）ではズーム・反転UIを出さず元トラックを送る。
- **左右反転ON/OFF**（UC要望、2026-09-28）：操作パネルの自分の行の「↔ 反転ON/OFF」。**送るカメラ映像そのもの**を反転する（`setupCameraZoom`内で、切り抜いた範囲をOffscreenCanvasに`setTransform(-1,0,0,1,w,0)`で描き直して`new VideoFrame(canvas, {timestamp})`。VideoFrameだけでは反転できないため）。相手の画面・配信画面・レイアウト録画すべて同じ向きになる。設定はlocalStorage `camMirror`（"1"/"0"、既定OFF）。
- 以前は自分のタイルだけCSS（`.tile.mirror`）で常に左右反転表示していたが廃止し、自分のタイルも送る映像と同じ向きで表示する。ホイール・Shift＋ドラッグの座標は`camMirror`がONのとき反転を戻して計算する。
