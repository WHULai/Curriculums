# 机器人的控制

## 第一优先级　必须能够独立写出

### 1. 等效惯量与摩擦系数

\[
\boxed{J_{\mathrm{eff}}=J_m+n^2J_L}
\]

\[
\boxed{f_{\mathrm{eff}}=f_m+n^2f_L}
\]

### 2. 电机四个基本方程

\[
\boxed{
\begin{aligned}
U_a&=R_ai_a+L_a\dot{i}_a+e_b\\
\tau&=k_ai_a\\
e_b&=k_b\dot{\theta}_m\\
\tau&=J\ddot{\theta}_m+f\dot{\theta}_m
\end{aligned}
}
\]

### 3. 忽略电感后的单关节传递函数

\[
\boxed{
\frac{\Theta_L(s)}{U_a(s)}
=\frac{nk_a}{s(R_aJs+R_af+k_ak_b)}
}
\]

### 4. 单位负反馈闭环传递函数

\[
\boxed{G_{\mathrm{闭}}=\frac{G}{1+G}}
\]

### 5. PD控制器

\[
\boxed{C(s)=\frac{k_p+sk_v}{n}}
\]

### 6. 临界阻尼

\[
\boxed{b=2\sqrt{mk}}
\]

### 7. 阻抗控制

\[
\boxed{
F_d=M\Delta\ddot{x}
+B\Delta\dot{x}
+K\Delta x
}
\]

### 8. 导纳控制

\[
\boxed{
Y_x(s)=\frac1{Ms^2+Bs+K}
}
\]

### 9. 力／位混合控制

\[
\boxed{S'=I-S}
\]

---

## 第二优先级　能够根据基本公式推导

| 知识点 | 公式 |
|---|---|
| 二阶系统标准形式 | \(s^2+2\zeta\omega_ns+\omega_n^2\) |
| 自然频率 | \(\omega_n=\sqrt{k/m}\) |
| 阻尼比 | \(\zeta=b/(2\sqrt{mk})\) |
| 直接反馈的闭环刚度 | \(k'=k+k_p\) |
| 直接反馈的闭环阻尼 | \(b'=b+k_v\) |
| 控制规律分解 | \(\alpha=m,\ \beta=b\dot{x}+kx\) |
| 分解后的临界阻尼 | \(k_v=2\sqrt{k_p}\) |
| 机械阻抗 | \(Z_v=Ms+B+K/s\) |
| 末端力转换为关节力矩 | \(\tau=J^TF\) |
| 导纳迭代 | \(a=(F-Bv-Kx)/M\) |