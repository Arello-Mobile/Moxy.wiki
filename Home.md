Moxy is Android MVP helper library

![schemmatic using](https://habrastorage.org/files/ac7/e3c/6f5/ac7e3c6f5eec4f498ab50e597606faa5.gif)

What's happened here:

1. At _View_ happened action ![blue square](https://habrastorage.org/files/88e/47f/0d5/88e47f0d5767494c9dc56879b2281d28.png), that is passed to _Presenter_
1. _Presenter_ sends command ![red circle](https://habrastorage.org/files/b0c/d57/199/b0cd57199d4f4bcea465aefb21061461.png) in _ViewState_
1. _Presenter_ starts async request ![green square](https://habrastorage.org/files/998/8b1/57f/9988b157f9b544fd89b4af4aea061f87.png) to _Model_
1. _ViewState_ adds a command ![red circle](https://habrastorage.org/files/b0c/d57/199/b0cd57199d4f4bcea465aefb21061461.png) in commands queue, and then passes it in _View_
1. _View_ brings itself into a state specified in the command ![red circle](https://habrastorage.org/files/b0c/d57/199/b0cd57199d4f4bcea465aefb21061461.png)</li>
1. _Presenter_ receives result of request ![green square](https://habrastorage.org/files/998/8b1/57f/9988b157f9b544fd89b4af4aea061f87.png) from _Model_
1. _Presenter_ sends two commands ![green circle](https://habrastorage.org/files/9bd/23f/e0c/9bd23fe0c88c4d8f8b4a498474a6ad09.png) and ![blue circle](https://habrastorage.org/files/70c/231/d6b/70c231d6bf6b432ba83d5ecf2e97aafd.png) in _ViewState_
1. _ViewState_ saves commands ![green circle](https://habrastorage.org/files/9bd/23f/e0c/9bd23fe0c88c4d8f8b4a498474a6ad09.png) and ![blue circle](https://habrastorage.org/files/70c/231/d6b/70c231d6bf6b432ba83d5ecf2e97aafd.png) in commads queue and send them in _View_
1. _View_ brings itself into a state specified in the commands ![green circle](https://habrastorage.org/files/9bd/23f/e0c/9bd23fe0c88c4d8f8b4a498474a6ad09.png) and ![blue circle](https://habrastorage.org/files/70c/231/d6b/70c231d6bf6b432ba83d5ecf2e97aafd.png)</li>
1. New/recreated _View_ attach to existing _Presenter_
1. _ViewState_ sends queue of saved commands to new/recreate _View_
1. New/recreated _View_ brings itself into a state specified in the commands ![red circle](https://habrastorage.org/files/b0c/d57/199/b0cd57199d4f4bcea465aefb21061461.png), ![green circle](https://habrastorage.org/files/9bd/23f/e0c/9bd23fe0c88c4d8f8b4a498474a6ad09.png) and ![blue circle](https://habrastorage.org/files/70c/231/d6b/70c231d6bf6b432ba83d5ecf2e97aafd.png)

# References
[_EN_] [Android without Lifecycle: MPVsV approach with Moxy](https://medium.com/@xanderblinov/6a3ae33521e)

[_RU_] [Moxy — реализация MVP под Android с щепоткой магии](https://habrahabr.ru/post/276189/)

[_RU_] [MVP на стероидах: заставляем робота писать код за вас](https://habrahabr.ru/company/redmadrobot/blog/305798/)

[_RU_] [Moxy. Из чего состоит и как этим пользоваться](http://www.slideshare.net/YuriShmakov/moxy)