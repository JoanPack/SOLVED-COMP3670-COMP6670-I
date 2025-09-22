Download Link: https://assignmentchef.com/product/SOLVED-COMP3670-COMP6670-I

<p></p>
<p>
	<strong><span>COMP3670 / COMP6670: Introduction to Machine Learning</span></strong> 
</p>
<p>
	<strong><span>Semester 2, 2025</span></strong> 
</p>
<p>
	<strong><span>Tutorial Week 2</span></strong> 
</p>
<p>
	In the lecture slides, the following table of derivatives of common functions are given.
</p>
<p>
	 
</p>
<p>
	The following useful rules are given, assuming g, h are differentiable functions.
</p>
<p>
	• If f(x) = g(x) + h(x), then f'(x) = g'(x) + h'(x).
</p>
<p>
	• If f(x) = g(x) − h(x), then f'(x) = g'(x) − h'(x).
</p>
<p>
	• If f(x) = c · g(x) where c is a constant, then f'(x) = c · g'(x).
</p>
<p>
	• (product rule) If f(x) = g(x) · h(x), then
</p>
<p>
	f'(x) = g(x) · h'(x) + g'(x) · h(x).
</p>
<p>
	<br>
</p>
<p>
	• (quotient rule) If f(x) = h(x)/g(x), when h(x) ≠ 0, we have:
</p>
<p>
	
</p>
<p>
	• (chain rule) If f(x) = g(h(x)), then
</p>
<p>
	f'(x) = g'(h(x)) · h'(x).
</p>
<p>
	<strong>Question 1&nbsp; &nbsp; &nbsp; Making sense of parameters of a hypothesis class</strong> 
</p>
<p>
	In a supervised learning task, each datapoint represents a second-hand tablet. The features are the phone’s capacity (x1) and age (x2), while the label is its price. A linear model is used:
</p>
<p>
	y = θ0 + θ1x1 + θ2x2 .
</p>
<p>
	What signs do you expect for θ0, θ1 and θ2? Justify your answer.
</p>
<p>
	<strong>Question 2&nbsp; &nbsp; &nbsp; Formal definition of derivative</strong> 
</p>
<p>
	Compute the derivative of f : R → R, f(x) = x3 by using the formal limit definition of the derivative.
</p>
<p>
	<strong>Question 3&nbsp; &nbsp; &nbsp; Differentiation using table and rules</strong>
</p>
<p>
	By using the table and rules provided at the beginning of this document, compute the derivatives of the following functions:
</p>
<p>
	(a) f(x) = e2x
</p>
<p>
	(b) f(x) = (2x + 1)e2x
</p>
<p>
	(c) f(x) = 1+x3/x2
</p>
<p>
	<strong>Question 4&nbsp; &nbsp; &nbsp; Local minima, local maxima, or neither?</strong> 
</p>
<p>
	Let f(x) = 2x3 − 21x2 + 60x + 4.
</p>
<p>
	(a) Compute f'(x), and verify that f'(5) = 0.
</p>
<p>
	(b) Factorize f'(x).
</p>
<p>
	(c) Without plotting the graph of f, determine whether x = 5 is a local minima of f, a local maxima of f, or neither.
</p>
<p>
	<strong>Question 5&nbsp; &nbsp; &nbsp; Computing the gradient of a multi-dimensional function</strong> 
</p>
<p>
	Let f(x1, x2, x3) = (x1)2e2x2
lnx3. Compute ∇f(x1, x2, x3).
</p>
<p>
	<strong>Question 6&nbsp; &nbsp; &nbsp; Gradient descent and step sizes</strong> 
</p>
<p>
	In the lecture, we gave an example of gradient descent on the function f(x) = x2.
</p>
<p>
	(a) For any step size λ, write down the explicit gradient descent update rule.
</p>
<p>
	(b) Using part (a), explain what will happen when
</p>
<p>
	(i) 0 &lt; λ &lt; 1
</p>
<p>
	(ii) λ = 1
</p>
<p>
	(iii) λ &gt; 1
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com