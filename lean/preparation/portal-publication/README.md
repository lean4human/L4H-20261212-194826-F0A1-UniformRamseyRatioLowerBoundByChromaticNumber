# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Uniform ratio lower bound for diagonal Ramsey numbers by chromatic number

## Original statement

    Do there exist a real constant $c>0$ and a positive integer $k_0$ such that for every positive integer $k\ge k_0$ and every finite simple graph $G$ with $\chi(G)=k$, the following inequality holds?
    $$
    R(G)>cR(k)
    $$

## Source or original work

    Erdős Problems, no. 87, second question, in the large-chromatic-number form of UC San Diego Ramsey Theory problem 13. Erdős's 1995 printing gives the historical ratio question with a zero limit subscript.

## Definitions and assumptions

    For a finite simple graph $G$, let $\chi(G)$ be its chromatic number. Write $R(G)$ for the least $N$ such that every red–blue edge colouring of the complete graph $K_N$ contains a monochromatic subgraph isomorphic to $G$. Copies are ordinary subgraphs. For the complete graph $K_k$ on $k$ vertices, set $R(k)=R(K_k)$.

## Source attribution

Authors: Paul Erdős

Location: Erdős Problems, no. 87, second question, equivalent to UC San Diego Ramsey Theory problem 13. Historical source: Erdős, 1995, Section II, item 15, printed p. 179.

Paul Erdős proposed the historical ratio question. The UC San Diego collection gives the uniform constant formulation for all chromatic numbers, and Thomas F. Bloom's index gives the equivalent version for sufficiently large chromatic numbers.

Previous manuscript commit: `bf515eb46f9322883830825ca9dfb799a57afc17`

## 中文题名

按色数比较对角 Ramsey 数的一致常数下界

## 中文题面

是否存在实常数 $c>0$ 和正整数 $k_0$，使得对每个正整数 $k\ge k_0$ 以及每个满足 $\chi(G)=k$ 的有限简单图 $G$，都有
$$
R(G)>cR(k)
$$
成立？

## 中文假设

设 $G$ 为有限简单图，$\chi(G)$ 为它的色数。记 $R(G)$ 为最小的 $N$，使得完全图 $K_N$ 的每一种红蓝边染色都含有一个与 $G$ 同构的单色子图。这里使用通常的子图。对 $k$ 阶完全图 $K_k$，记 $R(k)=R(K_k)$。

## 中文来源说明

《Erdős 问题索引》第 87 题第二问，对应 UCSD Ramsey 理论第 13 题的一致正常数下界。Erdős 1995 年印刷版的比值问法把极限下标印作趋于零。
