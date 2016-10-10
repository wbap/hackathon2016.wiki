# 落合チーム (Attention Control)
- abst
FristonのFree Energy Principleをニューラルネットで実装し、アテンションの調節を行うエージェント(Active Inference Network)を作成した。
![](https://raw.githubusercontent.com/KojiOchiai/wba_hack2016/develop/network.png)
![](https://raw.githubusercontent.com/KojiOchiai/wba_hack2016/develop/step8000_8100.png)

# 下村チーム (カップとコップの正しい扱い方)
- 無意識に身体が動くようになるメカニズムの解明　「習うより慣れろ」
![](https://drive.google.com/uc?export=view&id=0B86IUoIy95yvWW92RzY1MFg1dWM)

# 橋本チーム (バーチャルペット　HAL2016)
- abst
ARとAIをくみあせて、柴犬をバーチャルに再現してみた
![](https://dl.dropboxusercontent.com/u/956358/SS_hal2016.png)

# 野口チーム (title)
- 途中で重みをリセットしないまま、Lis上で複数のタスク・ゲームを次から次へ学習するニューラルネットの手法を試す。破壊的干渉を避けながら上手く転移学習を行うことを目標にする。
- ![](http://i.imgur.com/zcZC3HO.png)

# 大政チーム (記憶と予測を組み合わせた統合モデル)
- 外部記憶ユニット（MQN）と予測モデル（PredNet）を組み合わせた統合モデルを構築する。過去の記憶を外部記憶ユニットから引き出し、次に向かうべき対象を決定する。さらに予測モデルで移動している対象の異動先を推定して行動する。
- ![](https://github.com/masataka46/hackathon2016/blob/master/hackathon.jpg)

# 大戸チーム (記憶メカニズムを使って脱出ゲーム)
- ![](https://photos-6.dropbox.com/t/2/AADc3P9C8Pk46jZgQaPVgkLuBECzGB-bfseh_e3kciLEdA/12/552050447/jpeg/32x32/3/1476021600/0/2/exit.jpg/ENH68rUEGAIgAigC/R07G9daQ0LcKBDh3cs1F-EuvF0I7eztF4WeSGQGKD0Y?size_mode=3&dl=0&size=2048x1536)

# 加藤チーム (マルチエージェントの狩猟行動学習)
- エージェントを複数用意することで逃げる餌を追い詰めるような学習を行わせる。また、報酬の与え方によるエージェントの行動に変化が生じることを期待する。
- ![](https://github.com/wbap/hackathon2016/blob/master/kato-team.png)

# 大澤チーム (前頭前野Accumulatorを用いた動的抑制モデルと物理シミュレータを用いた強化学習)
- 【問題意識】LISやAtariのデモにありがちな「ランダムな行動」⇒探索空間が広い、生物っぽくない

- 【アプローチ】 環境とアルゴリズムの両方を改良
- 【やったこと１】物理シミュレータGazeboに,ROS,Gymを結合した環境をセットアップ
- 【結果１】Gazebo上でq学習で運動制御する例 / なめらかな1人称視点
- 【やったこと２】前頭前野の抑制/脱抑制に関する知見をまとめ、代表的なモデルの1つとして知られる「accumulatorモデルを脱抑制」に利用
- 【結果２】従来法と比較して、エージェントのふるまいが大きく変わることを示した。

- 【すごい】　環境からアルゴリズム、全体のプラットフォームまですべてセットアップした。
- 【おもろい】　LISのエージェントの気持ちを真剣に考えて、救ってあげた。
- 【脳っぽい】　前頭前野に関する前頭前野の[役割]や[生理学的知見]を総合的に踏まえてモデル化


- ![](https://github.com/iwawomaru/SAO/blob/master/osawa-abst.png)

# 名尾チーム (超人工生命の生存と進化)
- 我々は、外部環境および自分の状態、不規則に受ける力の影響を認知し、環境に適応する外形と行動を学習することができる超人工生命を作成した。
- ![](https://github.com/nao0811ta/wbap_v2_img/blob/master/20161010_01.png)
- ![](https://github.com/nao0811ta/wbap_v2_img/blob/master/2016-10-10%2012.00.48.png)

# 高橋チーム (エージェント同士のインタラクションによるランダムな地形上での戦闘の学習)
- ランダムに生成されるマップ上で、戦車型エージェント同士を対戦・学習させることにより、まるで生きている者同士のような見応えのある戦闘を目指す。
- ![](https://github.com/wbap/hackathon2016/blob/master/takahashi-team.png?raw=true)

# 森本チーム (title)
- abst
- 【テーマ】 PredNetの異常値検知性能を検証したい
- 【実験したこと】 逆走車の異常値検知
- 【結果】 以下の図のように、異常値を検知することができた
- image
![](https://github.com/totti-AI/sample/blob/master/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%200028-10-10%2012.11.22.png)
- 【brain-like】　神経科学的に妥当性のある、Predictive Codingをモデル化したPredNetの利用
- 【Interesting】　タスクの設定において、「逆走車を異常検知」を適切に設定できたこと
- 【Amazing】　PredNetが異常値検知性能があることを示すことができ、一般的な空間においても応用できる可能性があることがわかった