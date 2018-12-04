UniRxに関する情報を思い付くままに書き殴る場所。

## ReactiveProperty
### ReactivePropertyのSubscribe内で同じReactivePropertyの値を変えてはいけない
以下のコードは意図したようには動かない。

```csharp
private ReactiveProperty<int> foo = new ReactiveProperty<int>();

private void func() {
    // fooが1になったら自動的に2に変更
    this.foo.Where(x => x == 1).Subscribe(_ => this.foo.Value = 2);    // (1)

    this.foo.Where(x => x == 2).Subscribe(_ => {       // (2)
        // fooが2の間だけ何か処理を行い、2じゃなくなったら終了
        this.UpdateAsObservable()                      // (3)
            .TakeUntil(this.foo.Where(x => x != 2))    // (4)
            .Subscribe(_ => DoSomething());
    }

    // foo変更処理開始
    this.foo.Value = 1;    // (5)
}
```
(4)の部分に対して、fooが2になった後すぐにfooが1になるという情報が流れてきて、DoSomething()は1度も実行されずに終了してしまう。

カラクリは以下。
- `ReactiveProperty`内では`ObserverNode<T>`を線形リストの形で保持している。  
- `ReactiveProperty.Subscribe()`ではこのリストの最後に新しい`ObserverNode<T>`を生成して格納する。  
- `ReactiveProperty.RaiseOnNext()`ではこのリストの頭から順にOnNext()を発行する。  

この仕組みにより、上記コードはこんな風に動く。
1. (5)でfooが1に変更されたので、fooをSubscribeしている全てのSubscribeリスト(ObserverNode)に対して順にOnNext()を発行。
1. (1)が条件に合致するので、`foo.Value = 2`が実行される。
1. fooが2に変更されたので、fooをSubscribeしている全てのSubscribeリストに対して順にOnNext()を発行。
1. (2)が条件に合致するので、Subscribe()内が実行される。
1. (4)で新しくfooをSubscribeしているので、fooの **Subscribeリストの末尾に追加** される。
1. fooのSubscribeリスト全てに対して、fooが2に変更されたときのOnNext()発行終了。
1. まだ1.の処理の途中なので、引き続き残りのSubscribeリストに対して、fooが1に変更されたときのOnNext()を発行。
1. 残りのリストの中には(4)で追加したものも含まれるので、(4)に対してfooが1に変更された通知が来る。
1. fooが2じゃなくなったので、(3)は完了となる。


## デバッグ
### Debug()拡張メソッド
UniRxのデバッグはDo()メソッドばかり出てくるが、一時的な状況確認にはDebug()拡張メソッドが便利。  
Subscribe, OnNext, OnCompleteが発行されたタイミングでログ出力が行われます。  
[C#練習日記 - UniRx: Debug() 拡張メソッド](http://noriok.hatenadiary.jp/entry/2018/09/07/234618)

## ストリーム合成
ストリーム合成は以下のページの説明がわかりやすい。  
[LIGHT11-【Unity】【UniRx】ストリームの合成方法まとめ](http://light11.hatenadiary.com/entry/2018/11/20/225152)