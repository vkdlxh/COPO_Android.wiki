# オフ会出欠管理アプリ(仮)

## 概要
合コン、コンファランス、飲み会などオフ会の出欠を管理するアプリです。  
開催者はオフ会の情報を入力し会を開催するとQRコードが生成されます。  
生成されたQRコードを会場の入り口などで配置し  
参加者はQRコードを読み取り参加することができます。

## Architecture

### MVVM
* ViewModel
* LiveData
* DataBinding
* Firebase Auth
* Firebase Firestore
* Koin

## 機能
* オフ会を開催することができる
* 自分が開催したオフ会のリストと各オフ会の参加者の一覧を確認できる
* 自分が参加したオフ会のリストの確認ができる

### User
* Name
* Email
* PhoneNumber
* ProfileImage

### Room
* Title
* Description
* Userid(Admin)
* Date
* Location

### AttendanceInfo
* UserId
* RoomId
* AttendanceTime
* LeaveTime
