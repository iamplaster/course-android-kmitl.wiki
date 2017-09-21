# Lab 05 Wiki Note
* ในคลาสมีการสอน Fragment เพื่อนำมาใช้ประโยชน์ด้านต่าง ๆ เช่นความสะดวกในการนำไป Reuse
* Fragment ถูก Handle ด้วย Activity อีกทีนึง

หาก FindById Fragment ไม่ได้ให้
`getSupportFragmentManager().executePendingTransactions()`

เรียก Method จาก Activity ใน Fragment
`((MyActivityName)getActivity())`

เรียก Method จาก Fragment ใน Activity
`FragmentManager fragmentManager = getSupportFragmentManager();
FragmentName fragment = (FragmentName) fragmentManager.findFragmentById(R.id.fragmentId);`

สร้าง Fragment ใช้ `fragmentManager.beginTransaction()
                .add(R.id.fragmentId, new FragmentName()).commit();`
ถ้าจะแทนที่ให้เปลี่ยนเป็น add เป็น `replace(เหมือน add).addToBackStack(null)
                .commit();`
