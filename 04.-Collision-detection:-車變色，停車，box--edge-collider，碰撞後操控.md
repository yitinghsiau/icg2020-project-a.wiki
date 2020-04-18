本Project使用「OnCollision_」系列函數（OnCollisionEnter2D, OnCollisionStay2D, 以及OnCollisionExit2D）進行碰撞偵測。


車輛（包含Moving Car）的Collider為「車輛body」區域，我們使用Polygon Collider描繪車輛輪廓，以作為碰撞偵測區域。


Remark:
若將車輪劃定為Collision Box，則其在「壓過停車位Sensor時」會出現Collision Exit誤判；因此，為了簡化程式控制，本Project僅對車輛整體劃定單一的Collision Box。

***

場面上的其他障礙物（包含：Block及Moving Man）使用矩形Box Collider作為碰撞偵測區域；而場面的四個邊界及停車位方框（白色標線部分）則使用Edge collider劃定碰撞偵測範圍。

***

當任兩個物件的碰撞發生時，OnCollisionEnter2D函數會被觸發；程式會設定車輛速度=0，並使用Sprite Renderer將車輛顏色變換為紅色；另外，此時console會顯示「OnCollisionEnter2D」。

***

由於碰撞運算的time step為finite值，當碰撞發生時，車輛與被碰撞物的邊界會相互重疊；若設定碰撞物在stay時的速度 = 0，則會因此無法控制車輛（m_velocity=0會覆蓋掉input速度）。


為了解決此問題，當程式偵測到「OnCollisionStay2D」狀況觸發時，會先判定車輛為「車頭碰撞（forwardstopCheck=true）」或「車尾碰撞(backwardstopCheck=true)」，接著分別鎖定「加速控制」或「倒車控制」，使車輛只能往特定方向移動。


透過此設計，車輛在碰撞發生後只能往反方向移動，因此能避免「給定速度=0而造成的操控失效」，同時也能避免車輛繼續往碰撞物方向移動。


Remark:
為了避免forwardstopCheck與backwardstopCheck重複作動，導致上下箭頭鍵同時鎖定，程式使用stopCheck辨別車輛是否還在前進/後退碰撞過程，若未結束碰撞，則反方向的按鍵鎖定功能不會啟用。