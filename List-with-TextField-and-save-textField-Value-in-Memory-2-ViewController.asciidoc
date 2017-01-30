import UIKit

class ViewController: UICollectionViewController, UICollectionViewDelegateFlowLayout{
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
   navigationItem.title = "To-Do-List"
    
    collectionView?.backgroundColor = UIColor.gray
    collectionView?.alwaysBounceVertical = true
    
    collectionView?.register(TaskCell.self, forCellWithReuseIdentifier: "cellId")
    collectionView?.register(TaskHeader.self, forSupplementaryViewOfKind: UICollectionElementKindSectionHeader, withReuseIdentifier: "headerId")
  }
  
  var tasks = ["Buy Groceries", "Fill up fas", "Pay bills"]
  
  override func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
    return  tasks.count
  }
  
  override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
    let myTaskCell = collectionView.dequeueReusableCell(withReuseIdentifier: "cellId", for: indexPath) as! TaskCell
    myTaskCell.nameLabel.text = tasks[indexPath.item]
    return myTaskCell
  }
  
  func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {      // this func is in UICollectionViewDelegateFlowLayout
    return CGSize(width: view.frame.width, height: 50)
  }
  
  override func collectionView(_ collectionView: UICollectionView, viewForSupplementaryElementOfKind kind: String, at indexPath: IndexPath) -> UICollectionReusableView {
    let header = collectionView.dequeueReusableSupplementaryView(ofKind: kind, withReuseIdentifier: "headerId", for: indexPath) as! TaskHeader
    header.viewController = self
    return header
  }

  func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, referenceSizeForHeaderInSection section: Int) -> CGSize {
    return CGSize(width: view.frame.width, height: 100)
 }
  
  func addNewTask(taskName: String){
    tasks.append(taskName)
    collectionView?.reloadData()
  }
  
}
class TaskHeader: BaseCell {
  
  var viewController: ViewController?
  
  let taskNameTextField: UITextField = {
    let textField = UITextField()
    textField.placeholder = "Enter Task Name"
    textField.translatesAutoresizingMaskIntoConstraints = false
    textField.borderStyle = .roundedRect
    return textField
  }()
  
  let addTaskButton: UIButton = {
      let button = UIButton()
    button.setTitle("Add Task", for: .normal)
    button.setTitleColor(UIColor.blue, for: .normal)
    button.translatesAutoresizingMaskIntoConstraints = false
    return button
  }()
  
 override func setupViews(){
    addSubview(taskNameTextField)
  addSubview(addTaskButton)
  
  addTaskButton.addTarget(self, action: #selector(addTask), for: .touchUpInside)
  
    addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "H:|-8-[v0]-[v1(80)]-8-|", options: NSLayoutFormatOptions(), metrics: nil, views: ["v0": taskNameTextField, "v1": addTaskButton]))
    addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "V:|-24-[v0]-24-|", options: NSLayoutFormatOptions(), metrics: nil, views: ["v0": taskNameTextField]))
  addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "V:|-8-[v0]-8-|", options: NSLayoutFormatOptions(), metrics: nil, views: ["v0": addTaskButton]))
    
    
  }
  
  func addTask(){
    viewController?.addNewTask(taskName: taskNameTextField.text!)
    taskNameTextField.text = ""
  }
  
}




class TaskCell: BaseCell{
  
  
  
  let nameLabel: UILabel = {
    let label = UILabel()
    label.text = "Sample Text"
    label.font = UIFont.boldSystemFont(ofSize: 14)
    label.translatesAutoresizingMaskIntoConstraints = false
    return label
  }()
  
 override func setupViews(){
    addSubview(nameLabel)
    addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "H:|-8-[v0]-8-|", options: NSLayoutFormatOptions(), metrics: nil, views: ["v0": nameLabel]))
    addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "V:|-8-[v0]-8-|", options: NSLayoutFormatOptions(), metrics: nil, views: ["v0": nameLabel]))
    
    }
}

class BaseCell: UICollectionViewCell {
  
  override init(frame: CGRect){
    super.init(frame: frame)
    setupViews()
    
  }
  
  required init?(coder aDecoder: NSCoder) {
    fatalError("init(coder:) has not been implemented")
  }
  
  
  
  
  func setupViews(){
    
    
    
  }
}