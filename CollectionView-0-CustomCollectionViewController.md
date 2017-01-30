// CustomCollectionViewController

//
//  ViewController.swift
//  UICollectionViewWithCode
//
//  Created by Nazmul Hasan on 1/30/17.
//  Copyright © 2017 Nazmul Hasan. All rights reserved.
//

import UIKit

class CustomCollectionViewController: UICollectionViewController, UICollectionViewDelegateFlowLayout {

  let customCellIdentifier = "customCellIdentifier"
 
  override func viewDidLoad() {
    super.viewDidLoad()
    
    
  collectionView?.backgroundColor = UIColor.gray
    
   collectionView?.register(CustomCell.self, forCellWithReuseIdentifier: customCellIdentifier)
  
    }
  override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
    let customCell = collectionView.dequeueReusableCell(withReuseIdentifier: customCellIdentifier, for: indexPath) as! CustomCell
    customCell.nameLabel.text = names[indexPath.item]
    return customCell
  }
  let names = ["Mark Zuckerberg", "Bill Gates", "Steve Jobs"]
  override func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
    return names.count
  }

  
  func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {   //this func is in UIcollectionViewDelegateFlowLayout
    return CGSize(width: view.frame.width, height: 200)
  }

}

class CustomCell: UICollectionViewCell{
  
  override init(frame: CGRect) {
    super.init(frame: frame)
    setupViews()
 
  }
  
  let nameLabel: UILabel = {
    let label = UILabel()
    label.text = "Custom Text"
    label.translatesAutoresizingMaskIntoConstraints = false
    return label
  }()
  func setupViews(){
    backgroundColor = UIColor.green
    addSubview(nameLabel)
       addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "H:|-16-[v0]|", options: NSLayoutFormatOptions(), metrics: nil, views: ["v0": nameLabel]))
    addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "V:|[v0]|", options: NSLayoutFormatOptions(), metrics: nil, views: ["v0": nameLabel]))
    
  }
  
  required init?(coder aDecoder: NSCoder) {
    fatalError("init(coder:) has not been implemented")
  }
}
