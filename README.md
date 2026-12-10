\documentclass[12pt,a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[brazil]{babel}
\usepackage{amsmath,amssymb,amsthm}
\usepackage{geometry}
\usepackage{enumitem}
\usepackage{booktabs}
\usepackage{hyperref}

\geometry{top=2.5cm,bottom=2.5cm,left=2cm,right=2cm}

\title{\textbf{Roteiro Passo a Passo: Intervalo de Confian\c{c}a Aproximado e TRVG Aproximado (1 Amostra) com Exemplos}}
\author{Guia de Estudo -- Infer\^encia Estat\'istica}
\date{}

\begin{document}
\maketitle

\section{Intervalo de Confian\c{c}a Aproximado (Baseado no EMV)}

Seja $X_1, X_2, \dots, X_n$ uma amostra aleat\'oria com densidade ou fun\c{c}\~ao de massa $f(x;\theta)$, $\theta \in \Theta \subset \mathbb{R}$. Para construir um IC aproximado de n\'ivel $1-\gamma$:

\begin{enumerate}[label=\textbf{Passo \arabic*:}]
    \item \textbf{Escrever a verossimilhan\c{c}a e a log-verossimilhan\c{c}a:}
    \[
        L(\theta) = \prod_{i=1}^{n} f(X_i;\theta), \qquad
        \ell(\theta) = \ln L(\theta) = \sum_{i=1}^{n} \ln f(X_i;\theta).
    \]

    \item \textbf{Encontrar o EMV $\hat{\theta}$:}
    Resolva $\ell'(\theta) = 0$ (e verifique $\ell''(\hat{\theta}) < 0$, ou analise o suporte quando houver depend\^encia de $\theta$):
    \[
        \left.\frac{\partial \ell(\theta)}{\partial \theta}\right|_{\theta=\hat{\theta}} = 0.
    \]

    \item \textbf{Calcular a Informa\c{c}\~ao de Fisher:}
    Para uma observa\c{c}\~ao (sob condi\c{c}\~oes de regularidade):
    \[
        I_1(\theta) = -\mathbb{E}_\theta\!\left[\frac{\partial^2}{\partial \theta^2}\ln f(X;\theta)\right]
        = \mathbb{E}_\theta\!\left[\left(\frac{\partial}{\partial \theta}\ln f(X;\theta)\right)^2\right].
    \]
    Para a amostra de tamanho $n$:
    \[
        I_n(\theta) = n\,I_1(\theta).
    \]

    \item \textbf{Padronizar o EMV para a Normal Padr\~ao $\mathcal{N}(0,1)$:}
    Como assintoticamente $\hat{\theta} \stackrel{a}{\sim} \mathcal{N}\!\left(\theta,\; [I_n(\theta)]^{-1}\right)$, ao padronizar e substituir $\theta$ por $\hat{\theta}$ na vari\^ancia assint\'otica, obtemos:
    \[
        Z = \frac{\hat{\theta} - \theta}{\sqrt{[I_n(\hat{\theta})]^{-1}}} \stackrel{a}{\sim} \mathcal{N}(0,1).
    \]

    \item \textbf{Isolar $\theta$ e montar o IC aproximado de n\'ivel $1-\gamma$:}
    Usando a probabilidade aproximada $\mathbb{P}\!\left(-z_{1-\gamma/2} \le Z \le z_{1-\gamma/2}\right) \approx 1 - \gamma$:
    \begin{align*}
        -z_{1-\gamma/2} &\le \frac{\hat{\theta} - \theta}{\sqrt{[I_n(\hat{\theta})]^{-1}}} \le z_{1-\gamma/2} \\
        \hat{\theta} - z_{1-\gamma/2}\sqrt{[I_n(\hat{\theta})]^{-1}} &\le \theta \le \hat{\theta} + z_{1-\gamma/2}\sqrt{[I_n(\hat{\theta})]^{-1}}.
    \end{align*}
    Logo:
    \[
        \mathrm{IC}_{1-\gamma}(\theta) = \left[\, \hat{\theta} - z_{1-\gamma/2}\sqrt{[I_n(\hat{\theta})]^{-1}} \;;\; \hat{\theta} + z_{1-\gamma/2}\sqrt{[I_n(\hat{\theta})]^{-1}} \,\right],
    \]
    onde $\Phi(z_{1-\gamma/2}) = 1 - \gamma/2$.
\end{enumerate}

\section{Teste da Raz\~ao de Verossimilhan\c{c}a Generalizado Aproximado (1 Amostra)}

Considere testar $H_0: \theta \in \Theta_0$ contra $H_1: \theta \in \Theta \setminus \Theta_0$, com $\Theta_0 \subset \Theta$.

\begin{enumerate}[label=\textbf{Passo \arabic*:}]
    \item \textbf{Definir a estat\'istica TRVG $\Lambda(\mathbf{X})$:}
    \[
        \Lambda(\mathbf{X}) = \frac{\sup_{\theta \in \Theta_0} L(\theta;\mathbf{X})}{\sup_{\theta \in \Theta} L(\theta;\mathbf{X})}, \qquad 0 \le \Lambda(\mathbf{X}) \le 1.
    \]

    \item \textbf{Determinar os m\'aximos irrestrito e restrito:}
    \begin{itemize}
        \item No espa\c{c}o completo $\Theta$: maximize $\ell(\theta)$ em $\hat{\theta} = \arg\max_{\theta \in \Theta} \ell(\theta)$.
        \item Sob $H_0$ ($\Theta_0$): maximize $\ell(\theta)$ em $\hat{\theta}_0 = \arg\max_{\theta \in \Theta_0} \ell(\theta)$ (se $H_0:\theta=\theta_0$ for simples, $\hat{\theta}_0 = \theta_0$).
    \end{itemize}

    \item \textbf{Calcular $-2\ln \Lambda(\mathbf{X})$:}
    Usando $\ell(\theta) = \ln L(\theta)$:
    \[
        -2\ln \Lambda(\mathbf{X}) = -2\big[\ell(\hat{\theta}_0) - \ell(\hat{\theta})\big] = 2\big[\ell(\hat{\theta}) - \ell(\hat{\theta}_0)\big].
    \]
    Simplifique algebricamente usando as equa\c{c}\~oes de escore e somat\'orios amostrais.

    \item \textbf{Aplicar o Teorema de Wilks e escrever a Regi\~ao Cr\'itica (RC):}
    Sob $H_0$ (e condi\c{c}\~oes de regularidade), se $\Theta_0$ imp\~oe $r$ restri\c{c}\~oes independentes (graus de liberdade), ent\~ao:
    \[
        -2\ln \Lambda(\mathbf{X}) \stackrel{a}{\sim} \chi^2_r.
    \]
    Como valores pequenos de $\Lambda(\mathbf{X})$ correspondem a valores grandes de $-2\ln \Lambda(\mathbf{X})$, a regi\~ao cr\'itica aproximada de n\'ivel $\gamma$ \'e:
    \[
        \mathrm{RC} = \left\{\, \mathbf{x} \;:\; -2\ln \Lambda(\mathbf{x}) > \chi^2_{r,\,1-\gamma} \,\right\}.
    \]
\end{enumerate}

\section{Exemplo 1: Distribui\c{c}\~ao Weibull (Forma Conhecida)}

Seja $X_1, \dots, X_n$ amostra aleat\'oria de $\mathrm{Weibull}(k, \lambda)$, com forma $k > 0$ conhecida e escala $\lambda > 0$ desconhecida:
\[
    f(x;\lambda) = \frac{k}{\lambda}\left(\frac{x}{\lambda}\right)^{k-1}\exp\!\left[-\left(\frac{x}{\lambda}\right)^k\right], \qquad x > 0, \quad \lambda > 0.
\]

\subsection*{Parte A: EMV, Informa\c{c}\~ao de Fisher e IC Aproximado para $\lambda$}

\begin{enumerate}
    \item \textbf{Log-verossimilhan\c{c}a:}
    \begin{align*}
        \ell(\lambda) &= \sum_{i=1}^n \left[\ln k - k\ln\lambda + (k-1)\ln X_i - \lambda^{-k} X_i^k\right] \\
        &= n\ln k - nk\ln\lambda + (k-1)\sum_{i=1}^n \ln X_i - \lambda^{-k}\sum_{i=1}^n X_i^k.
    \end{align*}

    \item \textbf{EMV de $\lambda$:}
    \begin{align*}
        \frac{\partial \ell(\lambda)}{\partial \lambda} &= -\frac{nk}{\lambda} + k\lambda^{-k-1}\sum_{i=1}^n X_i^k = 0 \\
        \frac{nk}{\lambda} &= \frac{k}{\lambda^{k+1}}\sum_{i=1}^n X_i^k \\
        \hat{\lambda}^k &= \frac{1}{n}\sum_{i=1}^n X_i^k \implies \hat{\lambda} = \left(\frac{1}{n}\sum_{i=1}^n X_i^k\right)^{1/k}.
    \end{align*}
    Como $\frac{\partial^2 \ell}{\partial \lambda^2} = \frac{nk}{\lambda^2} - k(k+1)\lambda^{-k-2}\sum X_i^k$, avaliado em $\hat{\lambda}$ (onde $\sum X_i^k = n\hat{\lambda}^k$):
    \[
        \ell''(\hat{\lambda}) = \frac{nk}{\hat{\lambda}^2} - \frac{k(k+1)n\hat{\lambda}^k}{\hat{\lambda}^{k+2}} = -\frac{nk^2}{\hat{\lambda}^2} < 0.
    \]

    \item \textbf{Informa\c{c}\~ao de Fisher:}
    Para uma observa\c{c}\~ao, $\frac{\partial^2}{\partial \lambda^2}\ln f(X;\lambda) = \frac{k}{\lambda^2} - k(k+1)\lambda^{-k-2}X^k$. Como $X^k/\lambda^k \sim \mathrm{Exp}(1)$, $\mathbb{E}_\lambda[X^k] = \lambda^k$, logo:
    \begin{align*}
        I_1(\lambda) &= -\mathbb{E}_\lambda\!\left[\frac{k}{\lambda^2} - k(k+1)\lambda^{-k-2}X^k\right] \\
        &= -\frac{k}{\lambda^2} + \frac{k(k+1)}{\lambda^2} = \frac{k^2}{\lambda^2},
    \end{align*}
    e para a amostra de tamanho $n$:
    \[
        I_n(\lambda) = n\,I_1(\lambda) = \frac{nk^2}{\lambda^2}.
    \]

    \item \textbf{Padroniza\c{c}\~ao para $\mathcal{N}(0,1)$ e IC aproximado de n\'ivel $1-\gamma$:}
    Como $[I_n(\lambda)]^{-1} = \frac{\lambda^2}{nk^2}$, padronizando $\hat{\lambda}$ e substituindo $\lambda$ por $\hat{\lambda}$ no denominador:
    \[
        Z = \frac{\hat{\lambda} - \lambda}{\sqrt{\frac{\hat{\lambda}^2}{nk^2}}} = \frac{\hat{\lambda} - \lambda}{\frac{\hat{\lambda}}{k\sqrt{n}}} \stackrel{a}{\sim} \mathcal{N}(0,1).
    \]
    Isolando $\lambda$ entre $-z_{1-\gamma/2}$ e $z_{1-\gamma/2}$:
    \[
        \mathrm{IC}_{1-\gamma}(\lambda) = \left[\, \hat{\lambda} - z_{1-\gamma/2}\frac{\hat{\lambda}}{k\sqrt{n}} \;;\; \hat{\lambda} + z_{1-\gamma/2}\frac{\hat{\lambda}}{k\sqrt{n}} \,\right].
    \]
\end{enumerate}

\subsection*{Parte B: TRVG Aproximado para $H_0: \lambda = \lambda_0$ vs. $H_1: \lambda \neq \lambda_0$}

Aqui $\Theta = (0,\infty)$, $\Theta_0 = \{\lambda_0\}$ ($r=1$ grau de liberdade) e $\hat{\lambda}_0 = \lambda_0$. Usando $\sum_{i=1}^n X_i^k = n\hat{\lambda}^k$:
\begin{align*}
    \ell(\hat{\lambda}) - \ell(\lambda_0)
    &= \left[n\ln k - nk\ln\hat{\lambda} + (k-1)\sum_{i=1}^n \ln X_i - \hat{\lambda}^{-k}\sum_{i=1}^n X_i^k\right] \\
    &\quad - \left[n\ln k - nk\ln\lambda_0 + (k-1)\sum_{i=1}^n \ln X_i - \lambda_0^{-k}\sum_{i=1}^n X_i^k\right] \\
    &= nk\ln\!\left(\frac{\lambda_0}{\hat{\lambda}}\right) - \hat{\lambda}^{-k}(n\hat{\lambda}^k) + \lambda_0^{-k}(n\hat{\lambda}^k) \\
    &= nk\ln\!\left(\frac{\lambda_0}{\hat{\lambda}}\right) - n + n\left(\frac{\hat{\lambda}}{\lambda_0}\right)^k.
\end{align*}
Multiplicando por $2$, obtemos a estat\'istica:
\begin{align*}
    -2\ln \Lambda(\mathbf{X}) &= 2\big[\ell(\hat{\lambda}) - \ell(\lambda_0)\big] \\
    &= 2n\left[\left(\frac{\hat{\lambda}}{\lambda_0}\right)^k - k\ln\!\left(\frac{\hat{\lambda}}{\lambda_0}\right) - 1\right] \stackrel{a}{\sim} \chi^2_1 \quad (\text{sob } H_0).
\end{align*}
Portanto, a regi\~ao cr\'itica aproximada de n\'ivel $\gamma$ \'e:
\[
    \mathrm{RC} = \left\{\, \mathbf{x} \in (0,\infty)^n \;:\; 2n\left[\left(\frac{\hat{\lambda}}{\lambda_0}\right)^k - k\ln\!\left(\frac{\hat{\lambda}}{\lambda_0}\right) - 1\right] > \chi^2_{1,\,1-\gamma} \,\right\}.
\]

\section{Exemplo 2: Distribui\c{c}\~ao Gama (Forma $\alpha$ Conhecida)}

Seja $X_1, \dots, X_n$ amostra aleat\'oria de $\mathrm{Gama}(\alpha, \theta)$, com par\^ametro de forma $\alpha > 0$ conhecido e par\^ametro de taxa $\theta > 0$ desconhecido:
\[
    f(x;\theta) = \frac{\theta^\alpha}{\Gamma(\alpha)} x^{\alpha-1} e^{-\theta x}, \qquad x > 0, \quad \theta > 0.
\]

\subsection*{Parte A: Verossimilhan\c{c}a, EMV, Informa\c{c}\~ao de Fisher e IC Aproximado para $\theta$}

\begin{enumerate}
    \item \textbf{Fun\c{c}\~ao de verossimilhan\c{c}a $L(\theta)$ e log-verossimilhan\c{c}a $\ell(\theta)$:}
    \begin{align*}
        L(\theta) &= \prod_{i=1}^n \frac{\theta^\alpha}{\Gamma(\alpha)} X_i^{\alpha-1} e^{-\theta X_i} \\
        &= \frac{\theta^{n\alpha}}{[\Gamma(\alpha)]^n} \left(\prod_{i=1}^n X_i\right)^{\alpha-1} \exp\!\left(-\theta \sum_{i=1}^n X_i\right), \\[4pt]
        \ell(\theta) &= \ln L(\theta) = n\alpha\ln\theta - n\ln\Gamma(\alpha) + (\alpha-1)\sum_{i=1}^n \ln X_i - \theta\sum_{i=1}^n X_i.
    \end{align*}

    \item \textbf{EMV de $\theta$ (conta por conta):}
    Derivando $\ell(\theta)$ em rela\c{c}\~ao a $\theta$ e igualando a zero:
    \begin{align*}
        \frac{\partial \ell(\theta)}{\partial \theta} &= \frac{n\alpha}{\theta} - 0 + 0 - \sum_{i=1}^n X_i = 0 \\
        \frac{n\alpha}{\theta} &= \sum_{i=1}^n X_i \\
        \hat{\theta} &= \frac{n\alpha}{\sum_{i=1}^n X_i} = \frac{\alpha}{\bar{X}}.
    \end{align*}
    Verificando a segunda derivada:
    \[
        \frac{\partial^2 \ell(\theta)}{\partial \theta^2} = -\frac{n\alpha}{\theta^2} \implies \ell''(\hat{\theta}) = -\frac{n\alpha}{\hat{\theta}^2} < 0 \quad (\text{pois } n, \alpha, \hat{\theta}^2 > 0).
    \]
    Logo, $\hat{\theta}_{\mathrm{EMV}} = \frac{\alpha}{\bar{X}}$ \'e ponto de m\'aximo global.

    \item \textbf{Informa\c{c}\~ao de Fisher $I_1(\theta)$ e $I_n(\theta)$:}
    A log-densidade de uma \'unica observa\c{c}\~ao $X$ \'e:
    \[
        \ln f(X;\theta) = \alpha\ln\theta - \ln\Gamma(\alpha) + (\alpha-1)\ln X - \theta X.
    \]
    Derivando primeira e segunda vezes em rela\c{c}\~ao a $\theta$:
    \[
        \frac{\partial}{\partial \theta}\ln f(X;\theta) = \frac{\alpha}{\theta} - X, \qquad
        \frac{\partial^2}{\partial \theta^2}\ln f(X;\theta) = -\frac{\alpha}{\theta^2}.
    \]
    Calculando a informa\c{c}\~ao de Fisher para uma observa\c{c}\~ao e para a amostra de tamanho $n$:
    \[
        I_1(\theta) = -\mathbb{E}_\theta\!\left[-\frac{\alpha}{\theta^2}\right] = \frac{\alpha}{\theta^2}, \qquad
        I_n(\theta) = n\,I_1(\theta) = \frac{n\alpha}{\theta^2}.
    \]

    \item \textbf{Padroniza\c{c}\~ao para $\mathcal{N}(0,1)$ e IC aproximado de n\'ivel $1-\gamma$:}
    Invertendo $I_n(\theta)$, temos $[I_n(\theta)]^{-1} = \frac{\theta^2}{n\alpha}$. Padronizando $\hat{\theta}$ e substituindo $\theta$ por $\hat{\theta}$ no denominador:
    \[
        Z = \frac{\hat{\theta} - \theta}{\sqrt{\frac{\hat{\theta}^2}{n\alpha}}} = \frac{\hat{\theta} - \theta}{\frac{\hat{\theta}}{\sqrt{n\alpha}}} \stackrel{a}{\sim} \mathcal{N}(0,1).
    \]
    Isolando $\theta$ entre $-z_{1-\gamma/2}$ e $z_{1-\gamma/2}$:
    \begin{align*}
        -z_{1-\gamma/2} &\le \frac{\hat{\theta} - \theta}{\frac{\hat{\theta}}{\sqrt{n\alpha}}} \le z_{1-\gamma/2} \\
        -z_{1-\gamma/2}\frac{\hat{\theta}}{\sqrt{n\alpha}} &\le \hat{\theta} - \theta \le z_{1-\gamma/2}\frac{\hat{\theta}}{\sqrt{n\alpha}} \\
        \hat{\theta} - z_{1-\gamma/2}\frac{\hat{\theta}}{\sqrt{n\alpha}} &\le \theta \le \hat{\theta} + z_{1-\gamma/2}\frac{\hat{\theta}}{\sqrt{n\alpha}}.
    \]
    Portanto:
    \[
        \mathrm{IC}_{1-\gamma}(\theta) = \left[\, \hat{\theta} - z_{1-\gamma/2}\frac{\hat{\theta}}{\sqrt{n\alpha}} \;;\; \hat{\theta} + z_{1-\gamma/2}\frac{\hat{\theta}}{\sqrt{n\alpha}} \,\right], \quad \text{com } \hat{\theta} = \frac{\alpha}{\bar{X}}.
    \]
\end{enumerate}

\subsection*{Parte B: TRVG Aproximado para $H_0: \theta = \theta_0$ vs. $H_1: \theta \neq \theta_0$}

Aqui $\Theta = (0,\infty)$, $\Theta_0 = \{\theta_0\}$ ($r=1$ grau de liberdade) e $\hat{\theta}_0 = \theta_0$. Da equa\c{c}\~ao do EMV, temos $\sum_{i=1}^n X_i = \frac{n\alpha}{\hat{\theta}}$. Calculando a diferen\c{c}a $\ell(\hat{\theta}) - \ell(\theta_0)$ passo a passo:
\begin{align*}
    \ell(\hat{\theta}) - \ell(\theta_0)
    &= \left[n\alpha\ln\hat{\theta} - n\ln\Gamma(\alpha) + (\alpha-1)\sum_{i=1}^n \ln X_i - \hat{\theta}\sum_{i=1}^n X_i\right] \\
    &\quad - \left[n\alpha\ln\theta_0 - n\ln\Gamma(\alpha) + (\alpha-1)\sum_{i=1}^n \ln X_i - \theta_0\sum_{i=1}^n X_i\right] \\
    &= n\alpha\ln\hat{\theta} - n\alpha\ln\theta_0 - (\hat{\theta} - \theta_0)\sum_{i=1}^n X_i \\
    &= n\alpha\ln\!\left(\frac{\hat{\theta}}{\theta_0}\right) - (\hat{\theta} - \theta_0)\left(\frac{n\alpha}{\hat{\theta}}\right) \\
    &= n\alpha\left[\ln\!\left(\frac{\hat{\theta}}{\theta_0}\right) - \frac{\hat{\theta} - \theta_0}{\hat{\theta}}\right] \\
    &= n\alpha\left[\ln\!\left(\frac{\hat{\theta}}{\theta_0}\right) - 1 + \frac{\theta_0}{\hat{\theta}}\right].
\end{align*}
Multiplicando por $2$, obtemos a estat\'istica do teste:
\begin{align*}
    -2\ln \Lambda(\mathbf{X}) &= 2\big[\ell(\hat{\theta}) - \ell(\theta_0)\big] \\
    &= 2n\alpha\left[\frac{\theta_0}{\hat{\theta}} - \ln\!\left(\frac{\theta_0}{\hat{\theta}}\right) - 1\right] \stackrel{a}{\sim} \chi^2_1 \quad (\text{sob } H_0).
\end{align*}
Portanto, ao n\'ivel aproximado $\gamma$, rejeita-se $H_0$ se $\mathbf{X} \in \mathrm{RC}$, onde:
\[
    \mathrm{RC} = \left\{\, \mathbf{x} \in (0,\infty)^n \;:\; 2n\alpha\left[\frac{\theta_0}{\hat{\theta}} - \ln\!\left(\frac{\theta_0}{\hat{\theta}}\right) - 1\right] > \chi^2_{1,\,1-\gamma} \,\right\}.
\]

\end{document}
