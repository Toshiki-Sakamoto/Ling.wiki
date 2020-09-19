この入門編の内容の要点のみを砕いて書いていく
https://qiita.com/toRisouP/items/2f1643e344c741dd94f8

UniRxはC#のeventの上位互換であり、eventに比べてより柔軟な記述ができる

``` C#
public class TimerCounter : MonoBehaviour
{
    // イベントを発行する核となるインスタンス
    private Subject<int> timerSubject = new Subject<int>();

    // イベントの購読側だけを公開
    public IObservable<int> OnTimeChanged
    {
        get { return timerSubject; }
    }
}
```