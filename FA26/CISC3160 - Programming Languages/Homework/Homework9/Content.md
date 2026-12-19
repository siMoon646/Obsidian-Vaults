```scheme 
(define-syntax stream-cons
    (syntax-rules ()
        ((stream-cons a b) (cons a (delay b)))))
  
(define (stream-car stream)
    (car stream))

(define (stream-cdr stream)
    (force (cdr stream)))

(define (list->stream lst)
    (if (null? lst)
        '()
        (stream-cons (car lst) (list->stream (cdr lst)))))

(define (stream->list stream n)
    (if (zero? n)
        '()
        (cons (stream-car stream) (stream->list (stream-cdr stream) (- n 1)))))

(define (factorials n product)
    (stream-cons product (factorials (+ n 1) (* product (+ n 1)))))
  
(display (stream->list (factorials 1 1) 11))

(define (stream-ref stream n)
    (if (zero? n)
        (stream-car stream)
        (stream-ref (stream-cdr stream) (- n 1))))
  
(define (stream-map f stream)
    (if (null? stream)
        '()
        (stream-cons (f (stream-car stream)) (stream-map f (stream-cdr stream))))

(newline)
(display (stream->list (stream-map (lambda (x) (* x 2)) (list->stream '(1 2 3 4 5))) 5))

(define (stream-filter predicate stream)
    (cond
        ((null? stream) '())
        ((predicate (stream-car stream)) (stream-cons (stream-car stream) (stream-filter predicate (stream-cdr stream))))
        (else (stream-filter predicate (stream-cdr stream)))))

(define (stream-interlace stream1 stream2)
    (cond
        ((and (null? stream1) (null? stream2)) '())
        ((null? stream1) stream2)
        ((null? stream2) stream1)
        (else (stream-cons
        (stream-car stream1)
        (stream-cons (stream-car stream2)
        (stream-interlace (stream-cdr stream1) (stream-cdr stream2)))))))

  

(newline)
(display (stream->list (stream-interlace (list->stream '(1 2 3)) (list->stream '(a b c))) 6))

(define (integers_starting_from_n n)
    (stream-cons n (integers_starting_from_n (+ n 1)))

(newline)
(display (stream-ref (integers_starting_from_n 10) 3))    ; => 13

(define positive_integers
    (integers_starting_from_n 1))

(define multiples_of_7 (stream-filter (lambda (x) (= (modulo x 7) 0)) positive_integers))

(define (multiples_of_x x) (stream-filter (lambda (n) (= (modulo n x) 0)) positive_integers))

(newline)
(display (stream->list (multiples_of_x 3) 5))   ; => (3 6 9 12 15)
```