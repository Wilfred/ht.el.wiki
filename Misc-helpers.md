The existence of `ht-get*` might inspire other recursive functions (for working with trees of tables):

``` emacs-lisp
(defun ht-remove* (table &rest values)
  (if (= 1 (length values))
    (apply 'ht-remove table values)
    (ht-remove
      (apply 'ht-get* table (-drop-last 1 values))
      (-last-item values))))

(defun ht-set* (table &rest values)
  ;; must be called with at least 2 values
  (if (= 2 (length values))
    (apply 'ht-set! table values)
    (let ((key (first values))
           (next (-drop 1 values)))
      (unless (ht-contains-p table key)
        (ht-set! table key (ht)))
      (unless (hash-table-p (ht-get table key))
        (message "warn: ht-set*: trying to set value on non-table"))
      (apply 'ht-set* (ht-get table key) next)))
  table)


```