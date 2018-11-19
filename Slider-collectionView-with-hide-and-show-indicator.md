//
//  Learning.swift
//  Learn English for Kids
//
//  Created by Nazmul Hasan on 5/9/18.
//  Copyright © 2018 AZNAZGame. All rights reserved.
//



import UIKit
import Foundation



struct ViewSize {
    static var width: CGFloat = 0.0
    static var height: CGFloat = 0.0
}



class LearningCollectionView: UICollectionViewController, UICollectionViewDelegateFlowLayout {
    
    let learnCellId = "learncellid"
    
    let countries = ["Qatar","Argentina", "Australia", "Brazil", "Canada", "China", "France", "Germany", "India", "Indonesia", "Italy", "Japan", "Republic of Korea", "Mexico", "Russia", "Saudi Arabia", "South Africa", "Turkey", "United Kingdom", "United States", "Singapore","Brunei","Kuwait","United Arab Emirates","Switzerland","Hong Kong","Netherland","Bahrain","Finland","Oman","Belgium","Denmark","Taiwan","Austria","Iceland","Sweden"]
    
   // let flags = ["Qatar","Argentina", "Australia", "Brazil", "Canada", "China", "France", "Germany", "India", "Indonesia", "Italy", "Japan", "Republic_of_Korea", "Mexico", "Russia", "Saudi_Arabia", "South_Africa", "Turkey", "United_Kingdom", "United_States", "Singapore","Brunei","Kuwait","United_Arab Emirates","Switzerland","Hong Kong","Netherland","Bahrain","Finland","Oman","Belgium","Denmark","Taiwan","Austria","Iceland","Sweden"]
    
    override func viewDidLoad() {
       super.viewDidLoad()
        
                ViewSize.width = self.view.frame.size.width
                ViewSize.height = self.view.frame.size.height
        
        
        navigationItem.title = "image Item name"
        
        self.collectionView?.backgroundColor = .lightGray
        self.collectionView?.isPagingEnabled = true
        
        collectionView?.register(LearningCell.self, forCellWithReuseIdentifier: learnCellId)
        
        setupLeftAndRightArrow()
    }
    
    lazy var arrow_leftBtn: UIButton = {
        let btn = UIButton()
        btn.setImage(UIImage(named: "arrow_left"), for: .normal)
        btn.addTarget(self, action: #selector(arrowLeftBtnClick), for: .touchUpInside)
        btn.translatesAutoresizingMaskIntoConstraints = false
        return btn
    }()
    
    @objc func arrowLeftBtnClick() {
        let collectionBounds = self.collectionView?.bounds
        let contentOffset = CGFloat(floor((self.collectionView?.contentOffset.x)! - (collectionBounds?.size.width)!))
        self.moveToFrame(contentOffset: contentOffset)
    }
    
    lazy var arrow_rightBtn: UIButton = {
        let btn = UIButton()
        btn.setImage(UIImage(named: "arrow_right"), for: .normal)
        btn.addTarget(self, action: #selector(arrowRightBtnClick), for: .touchUpInside)
        btn.translatesAutoresizingMaskIntoConstraints = false
        
        return btn
    }()
    
    @objc func arrowRightBtnClick() {
        let collectionBounds = self.collectionView?.bounds
        let contentOffset = CGFloat(floor((self.collectionView?.contentOffset.x)! + (collectionBounds?.size.width)!))
        self.moveToFrame(contentOffset: contentOffset)
    }
    
    func moveToFrame(contentOffset : CGFloat) {
        let frame: CGRect = CGRect(x : contentOffset ,y : (self.collectionView?.contentOffset.y)! ,width : (self.collectionView?.frame.width)!,height : (self.collectionView?.frame.height)!)
        self.collectionView?.scrollRectToVisible(frame, animated: true)
    }
    
    
    func setupLeftAndRightArrow() {
        
        
        self.view.addSubview(arrow_leftBtn)
        self.view.addSubview(arrow_rightBtn)
        
       
        arrow_leftBtn.topAnchor.constraint(equalTo: self.view.topAnchor, constant: ViewSize.width / 6).isActive = true
        arrow_leftBtn.leftAnchor.constraint(equalTo: self.view.leftAnchor, constant: 10).isActive = true
        arrow_leftBtn.widthAnchor.constraint(equalToConstant: 45).isActive = true
        arrow_leftBtn.heightAnchor.constraint(equalToConstant: 45).isActive = true
        
        
        arrow_rightBtn.topAnchor.constraint(equalTo: self.view.topAnchor, constant: ViewSize.width / 6).isActive = true
        arrow_rightBtn.widthAnchor.constraint(equalToConstant: 45).isActive = true
        arrow_rightBtn.heightAnchor.constraint(equalToConstant: 45).isActive = true
        arrow_rightBtn.rightAnchor.constraint(equalTo: self.view.rightAnchor, constant: -10).isActive = true
        
    }
    override func numberOfSections(in collectionView: UICollectionView) -> Int {
        return 1
    }
    
    override func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return countries.count
    }
    
    override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        
        let cell = collectionView.dequeueReusableCell(withReuseIdentifier: learnCellId, for: indexPath) as! LearningCell
        cell.titleLabel.text = countries[indexPath.item]
      //  cell.imageView.image = UIImage(named: flags[indexPath.item])
        return cell
    }
    
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {
        return CGSize(width: self.view.frame.width, height: self.view.frame.height)
    }
    
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumLineSpacingForSectionAt section: Int) -> CGFloat {
        return 0
    }
    
    override func collectionView(_ collectionView: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt indexPath: IndexPath)
    {
        arrow_rightBtn.isHidden = (indexPath.row == collectionView.numberOfItems(inSection: 0) - 1)
        arrow_leftBtn.isHidden = (indexPath.row == 0)
    }
}



