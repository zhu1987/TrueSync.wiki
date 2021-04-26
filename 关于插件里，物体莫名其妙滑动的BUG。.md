namespace TrueSync
{
    /// <summary>
    /// A vector structure.
    /// </summary>
    [Serializable]
    public struct TSVector
    {

        private static FP ZeroEpsilonSq = 0.2;


这个位置如果用作者的默认值TSMath.Epsilon，会导致物体莫名其妙滑动。
初步猜想应该是值过于要求“精确”导致的，类似于我们做寻路时，会把到达点取成以那个点为中心的一个小范围，而不是刚好那个点。
我改成0.2效果还行。