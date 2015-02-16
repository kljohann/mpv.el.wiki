Welcome to the mpv.el wiki!

# Tips
# Using org-mode for transcription

To create a `mpv:` link type that is completely analogous to `file:` links
but opens using `mpv-play` instead, use:

```emacs
(org-add-link-type "mpv" #'mpv-play)
(defun org-mpv-complete-link (&optional arg)
  (replace-regexp-in-string
   "file:" "mpv:"
   (org-file-complete-link arg)
   t t))
```

In my transcriptions I use the description list format of `org-timer-item`:
```
- 0:02:21 :: Finding the smallest and second smallest element.
```

Using the following advice for `org-timer-item` *M-RET* will insert a timestamp
with the current playback position when no org-timer is running:

```emacs
(defun org-timer-item--mpv-insert-playback-position (fun &rest args)
  "When no org timer is running but mpv is alive, insert playback position."
  (if (and
       (not org-timer-start-time)
       (mpv-live-p))
      (mpv-insert-playback-position t)
    (apply fun args)))
(advice-add 'org-timer-item :around
            #'org-timer-item--mpv-insert-playback-position)
```

You can further add the following snippet to have mpv seek to the position
of a timestamp when pressing /RET/ in an org buffer:

```emacs
(add-hook 'org-open-at-point-functions #'mpv-seek-to-position-at-point)
`̀ `